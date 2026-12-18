---
slug: postgres-job-queue-skip-locked-measured
title: "A Job Queue in Postgres, Measured: SKIP LOCKED, Crashed Workers and the Index You Need"
excerpt: "Many teams run background jobs from a Postgres table instead of a separate queue. We ran five ways of claiming jobs with 8 workers on PostgreSQL 16: one processed jobs up to 2.7 times each, one was 8 times slower, and FOR UPDATE SKIP LOCKED did it right. Then we crashed workers, held a transaction open and tried three indexes."
tags: ["backend", "postgres", "queues", "concurrency", "databases"]
cover: /blog-images/postgres-job-queue-skip-locked-measured/cover.png
---

Sending emails, resizing images, calling a slow API: most apps have work that should happen *after* the request, in the background. The usual answer is a job queue. A dedicated broker (RabbitMQ, SQS, Redis-based queues) is one option, but many teams start with a `jobs` table in the Postgres database they already run. It is one less system to operate, and a job can be inserted in the same transaction as the data it belongs to, so it cannot get lost or be created for a change that was rolled back.

The hard part is the **claim**: several workers ask for "the next pending job" at the same moment, and each job must go to exactly one of them. There are several common ways to write that query, and they do not behave the same under load.

So we measured them. The setup:

- **PostgreSQL 16.15** on a 4-core machine, Node.js with `pg` 8.23.1.
- A `jobs` table with **400 pending jobs** and **8 workers**, each on its own connection. A job takes 10 ms of "work" (a timer), so the best possible time is 400 × 10 ms ÷ 8 = **500 ms**.
- Every worker writes a row to a `runs` table when it starts a job, so we can count how many times each job ran.
- Each pattern ran 3 times on a fresh table.

A few terms first:

- **Row lock:** a lock Postgres takes on a single row, for example with `SELECT ... FOR UPDATE`. Another transaction that wants the same lock waits until the first one commits or rolls back.
- **Race condition:** a bug where the result depends on the exact timing of two processes. Here, two workers both read "job 7 is pending" before either marks it as taken.
- **At-least-once delivery:** a job may run more than once (after a crash, say), but never zero times. Exactly-once is not achievable when a worker can die halfway through, so jobs should be safe to repeat.

## The results

> **Short answer:** Reading a pending job and then updating it ran jobs up to 2.7 times each. `FOR UPDATE` without `SKIP LOCKED` was correct but nearly serial. `FOR UPDATE SKIP LOCKED` ran each job once at close to full parallel speed.

| Claim pattern | Time for 400 jobs | Job runs (should be 400) | Wasted claims |
|---|---|---|---|
| `naive`: `SELECT` pending, then `UPDATE` it | 1,613 to 1,757 ms | **998 to 1,098** | 0 |
| `checkAndSet`: `SELECT`, then `UPDATE ... WHERE status = 'pending'` | 625 to 642 ms | 400 | **424 to 612** lost races |
| `forUpdate`: `SELECT ... FOR UPDATE` in a transaction | **4,705 to 4,959 ms** | 400 | 0 |
| `skipLocked`: `SELECT ... FOR UPDATE SKIP LOCKED` in a transaction | 601 to 603 ms | 400 | 0 |
| `claimUpdate`: one `UPDATE ... WHERE id = (SELECT ... SKIP LOCKED)` | 626 to 647 ms | 400 | 0 |

![Bar chart of the time to process 400 jobs with 8 workers: naive about 1.7 seconds with duplicates, check-and-set 0.63, FOR UPDATE 4.8, SKIP LOCKED 0.60, and the single UPDATE claim 0.63 seconds, against an ideal of 0.5 seconds.](/blog-images/postgres-job-queue-skip-locked-measured/results.svg)

## 1. Read, then update: the race

> **Short answer:** Between your `SELECT` and your `UPDATE`, other workers read the same row. In our runs, 400 jobs were run 998 to 1,098 times.

This is the version most people write first:

```sql
SELECT id FROM jobs WHERE status = 'pending' ORDER BY id LIMIT 1;
-- ...then, in the app:
UPDATE jobs SET status = 'running' WHERE id = $1;
```

Each statement is correct on its own. The bug is the gap between them. All eight workers poll at about the same moment, all eight see the same oldest pending job, and all eight mark it running and do the work. Every job in our test ran, but on average each ran about 2.6 times. For emails, that is a customer getting the same receipt two or three times; for payments, worse.

Here is the interleaving that causes it, replayed step by step, next to the two fixes covered below:

```javascript-run
// Two workers, one table, and the order in which their statements run.
// This replays the interleaving that caused duplicates in our Postgres test.
function run(pattern) {
  const jobs = { 1: "pending", 2: "pending" };
  const processed = [];
  const seen = {};

  const firstPending = () => Object.keys(jobs).find((id) => jobs[id] === "pending");

  const steps = {
    naive: [
      ["A", "select", () => { seen.A = firstPending(); }],
      ["B", "select", () => { seen.B = firstPending(); }],
      ["A", "update", () => { jobs[seen.A] = "running"; processed.push("A ran job " + seen.A); }],
      ["B", "update", () => { jobs[seen.B] = "running"; processed.push("B ran job " + seen.B); }],
    ],
    checkAndSet: [
      ["A", "select", () => { seen.A = firstPending(); }],
      ["B", "select", () => { seen.B = firstPending(); }],
      ["A", "update ... and status = pending", () => {
        if (jobs[seen.A] === "pending") { jobs[seen.A] = "running"; processed.push("A ran job " + seen.A); }
        else processed.push("A lost the race, retries");
      }],
      ["B", "update ... and status = pending", () => {
        if (jobs[seen.B] === "pending") { jobs[seen.B] = "running"; processed.push("B ran job " + seen.B); }
        else processed.push("B lost the race, retries");
      }],
    ],
    skipLocked: [
      ["A", "select ... for update skip locked", () => {
        seen.A = firstPending(); jobs[seen.A] = "locked by A";
      }],
      ["B", "select ... for update skip locked", () => {
        seen.B = firstPending(); jobs[seen.B] = "locked by B";
      }],
      ["A", "work, commit", () => { processed.push("A ran job " + seen.A); }],
      ["B", "work, commit", () => { processed.push("B ran job " + seen.B); }],
    ],
  }[pattern];

  for (const [, , action] of steps) action();
  return processed.join("; ");
}

for (const pattern of ["naive", "checkAndSet", "skipLocked"]) {
  console.log(pattern.padEnd(12) + run(pattern));
}
```

Output:

```text
naive       A ran job 1; B ran job 1
checkAndSet A ran job 1; B lost the race, retries
skipLocked  A ran job 1; B ran job 2
```

## 2. Check-and-set: correct, but busy

> **Short answer:** Adding `AND status = 'pending'` to the `UPDATE` and checking the row count makes it correct. But workers keep losing the race to the same row: 424 to 612 wasted round trips for 400 jobs.

```sql
UPDATE jobs SET status = 'running' WHERE id = $1 AND status = 'pending';
-- 0 rows updated means another worker got it first: try again
```

This is **optimistic concurrency**: assume no one else is touching the row, and detect it when they did. It never ran a job twice, and the total time was fine. But all workers still chase the *same* oldest job, so most claims fail and retry. With 8 workers that meant more wasted queries than successful ones; with 50 workers it would be far worse, and every one of those is load on the database.

## 3. `FOR UPDATE`: correct, but one at a time

> **Short answer:** Locking the row inside a transaction stops duplicates, but every other worker then waits on that same locked row. 8 workers took 4.7 to 5.0 seconds, about the same as one worker doing all 400 jobs (4 seconds of work).

```sql
BEGIN;
SELECT id FROM jobs WHERE status = 'pending' ORDER BY id LIMIT 1 FOR UPDATE;
-- do the work, then:
UPDATE jobs SET status = 'done' WHERE id = $1;
COMMIT;
```

The first worker locks the oldest job. The other seven try to lock the same row and *block* until the first commits. Then Postgres re-checks the row, sees it is no longer pending, and moves on to the next row, which the next worker has meanwhile locked. The workers form a line. Adding workers does nothing for throughput.

## 4. `FOR UPDATE SKIP LOCKED`: the answer

> **Short answer:** `SKIP LOCKED` tells Postgres to skip rows another transaction has locked instead of waiting for them. Each worker gets a different job right away. 601 to 603 ms, each job once.

```sql
BEGIN;
SELECT id FROM jobs WHERE status = 'pending' ORDER BY id LIMIT 1
FOR UPDATE SKIP LOCKED;
-- do the work, then:
UPDATE jobs SET status = 'done' WHERE id = $1;
COMMIT;
```

That one clause turned the 4.8-second queue into a 0.6-second one, within 20% of the 500 ms ideal (the rest is round trips and the polling of idle workers at the end). [PostgreSQL's `SELECT` documentation](https://www.postgresql.org/docs/current/sql-select.html) explains that skipping locked rows gives an inconsistent view of the data, which is why it is not for general queries, and names queue-like tables as the use case it is meant for. It has been available since PostgreSQL 9.5.

![Two workers and four rows: with FOR UPDATE, worker B waits on the row worker A has locked; with SKIP LOCKED, worker B skips it and locks the next row.](/blog-images/postgres-job-queue-skip-locked-measured/skip-locked.svg)

## 5. Holding a transaction during the work has two costs

> **Short answer:** The lock lives as long as the transaction, so each running job keeps a database connection busy, and an open transaction stops `VACUUM` from cleaning up. In our test, one open worker transaction left all 100,000 dead rows behind.

Pattern 4 keeps the transaction open while the job runs. That is simple and crash-safe (next section), but:

- **One connection per running job.** With 50 workers on 30-second jobs, that is 50 connections sitting idle in a transaction. Postgres connections are not cheap; our default `max_connections` was 100.
- **Vacuum is held back.** When rows are updated, Postgres keeps the old versions ("dead rows") until no running transaction could still need them; `VACUUM` then removes them. We updated 100,000 job rows and ran `VACUUM`. With no worker transaction open, **0** dead rows were left. With one worker sitting in a `SKIP LOCKED` transaction, **100,000** were left. A queue table churns constantly, so a long-running job can make it, and its indexes, grow quickly.

The alternative is a **lease**: claim the job in one short statement that marks it running with an expiry time, commit, and then do the work outside any transaction.

```sql
UPDATE jobs
SET status = 'running',
    locked_until = now() + interval '5 minutes',
    attempts = attempts + 1
WHERE id = (
  SELECT id FROM jobs
  WHERE status = 'pending'
     OR (status = 'running' AND locked_until < now())  -- reclaim expired leases
  ORDER BY id
  LIMIT 1
  FOR UPDATE SKIP LOCKED
)
RETURNING id, attempts;
```

This was our `claimUpdate` row in the results: 626 to 647 ms, each job once. The `SKIP LOCKED` is still there, but only for the few milliseconds of the claim.

## 6. What happens when a worker crashes?

> **Short answer:** With a transaction lock, the job is free again as soon as the connection drops: 8 ms in our test. With a lease, it comes back when the lease expires, but only if your claim query reclaims expired leases. Without that clause, the job was stuck for good.

We claimed a job and then destroyed the worker's connection, like a process that crashes, and timed how long until another worker could claim it:

| Pattern | Job claimable again after |
|---|---|
| `SKIP LOCKED`, lock held in a transaction | **8 ms** |
| Lease of 3 s, claim also takes expired leases | **3,036 ms** (attempts = 2) |
| Lease of 3 s, claim only takes `pending` jobs | **never** (gave up after 6 s) |

The transaction version is automatic: Postgres rolls back the dead connection transaction and the row lock goes with it. We only tested a clean connection close; if a worker machine vanishes from the network without closing its connection, the server takes longer to notice, depending on TCP keepalive settings.

The lease version is only as good as its reclaim clause. A job stuck in `running` with nobody working on it is the classic silent failure of home-made queues. Two related details:

- Pick a lease longer than your slowest job, or have long jobs **extend** their lease periodically, or a slow job will be picked up a second time while it is still running.
- Use `attempts` to stop retrying a job that crashes the worker every time, and move it to a `failed` state after a few tries.

![Timeline of a crashed worker: with a transaction lock the job is free a few milliseconds after the crash; with a lease it becomes claimable when the lease expires, and without a reclaim clause it stays stuck.](/blog-images/postgres-job-queue-skip-locked-measured/crash.svg)

## 7. The index that keeps the claim fast

> **Short answer:** Old finished jobs pile up. With only the primary key, the claim query walked past 1,000,000 done rows to find a pending one: 130 ms per claim. A partial index on pending jobs made it 0.14 ms, and the index was 16 kB.

We filled the table with 1,000,000 `done` jobs and 100 `pending` ones (newest, so highest ids), then timed the `SKIP LOCKED` claim, median of 21 runs:

| Index | Claim time (median) | Index size | What the plan did |
|---|---|---|---|
| Primary key only | **129.7 ms** | (none extra) | Walked the primary key in id order; "Rows Removed by Filter: 1000000" |
| `CREATE INDEX ON jobs (status)` | 0.31 ms | 6,792 kB | Found the 100 pending rows, then sorted them by id |
| `CREATE INDEX ON jobs (id) WHERE status = 'pending'` | **0.14 ms** | **16 kB** | Read the first entry of the partial index |

A **partial index** only contains rows that match its `WHERE` clause, so it stays tiny no matter how much history the table keeps, and it is already in id order. The query's `WHERE status = 'pending'` must match the index condition for Postgres to use it. If you reclaim expired leases in the same query (section 5), an `OR` on `running` rows may need its own index, for example on `locked_until WHERE status = 'running'`.

Also delete or archive old `done` rows on a schedule. Even with a good index, a table that grows forever makes vacuum and backups slower.

## When to use a real queue instead

Postgres is a good queue when job volume is moderate and you value transactional inserts and one fewer system. Our 8 workers handled about 650 jobs per second at 10 ms per job without the database being the limit, but we did not test the upper bound, and it depends heavily on your hardware and job length. Signs you have outgrown it are thousands of jobs per second, many separate consumers that each need every message (fan-out), or job traffic hurting the rest of the database. If you need scheduling, priorities or `LISTEN`/`NOTIFY` to avoid polling, look at an existing Postgres-backed job library before building those parts yourself; check that its claim query uses `SKIP LOCKED` or an equivalent.

## Cheat sheet

| Question | Answer from our tests |
|---|---|
| Can I `SELECT` then `UPDATE`? | No: 400 jobs ran 998 to 1,098 times |
| Does `AND status = 'pending'` fix it? | Yes, but 424 to 612 lost races per 400 jobs |
| Does `FOR UPDATE` fix it? | Correct, but 8 workers ran at single-worker speed (4.7 s vs 0.6 s) |
| What should I use? | `FOR UPDATE SKIP LOCKED` |
| Hold the transaction during work? | Simple and crash-safe, but one connection per job and it blocks vacuum (100,000 dead rows kept) |
| Lease instead? | Short claim + `locked_until`; your claim must reclaim expired leases or crashed jobs stay stuck |
| Index? | Partial index on `(id) WHERE status = 'pending'`: 130 ms to 0.14 ms |
| Delivery guarantee? | At least once; make jobs safe to run twice |

Making jobs safe to run twice is its own topic; [idempotency keys](/blog/idempotency-keys-safe-api-retries) cover the same idea for APIs, and [retries with backoff and jitter](/blog/retries-backoff-jitter-retry-budgets) cover what a worker should do when a job fails.
