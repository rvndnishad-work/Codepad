---
slug: n-plus-one-queries-measured
title: "The N+1 Query Problem, Measured: 101 Fast Queries That Take a Second"
excerpt: Each query takes a fraction of a millisecond, yet the page takes a second. We loaded the same 50-post feed from Postgres four ways (N+1, parallel N+1, batched and a single query) with 0, 2 and 10 ms of network latency, then checked what Prisma actually sends for include, findUnique and relationLoadStrategy.
tags: ["backend", "databases", "postgres", "orm", "performance"]
cover: /blog-images/n-plus-one-queries-measured/cover.png
---

You add a feed page: the 50 newest posts, each with its author's name and a comment count. Locally it is instant. In production it takes a second. Every query in the slow-query log is under a millisecond, the database CPU is idle, and nothing looks wrong.

That is the **N+1 query problem**. You run one query to get a list (the "1"), then one more query for *each* item in the list (the "N"). Each query is fast. There are just a lot of them, and each one has to cross the network and back before the next one starts.

It is one of the most common performance bugs in backend code, and a staple interview question ("What is the N+1 problem and how do you fix it?"). It is also easy to measure, so we did. Every number below comes from Postgres 16.15 on one machine, a Node 22 app using `pg` 8.23.1, and Prisma 6.19.3.

## Terms used in this post

- **Round trip:** a request from the app to the database and the reply coming back. Its duration is the **round-trip time (RTT)**, mostly network latency.
- **ORM (object-relational mapper):** a library that lets you query the database with objects and methods instead of SQL, for example Prisma, TypeORM, Sequelize, Django ORM, ActiveRecord or Hibernate.
- **Lazy loading:** an ORM feature that runs a query the moment you access a related object (`post.author`). Convenient, and the usual way N+1 sneaks in.
- **Eager loading:** asking for related objects up front (`include`, `JOIN FETCH`, `select_related`, `includes`), so the ORM fetches them in one or two queries.

## The setup

A small blog schema in Postgres, with indexes on every foreign key:

- 1,000 `authors`
- 50,000 `posts` (each with an `author_id` and `created_at`)
- 250,000 `comments` (each with a `post_id`)

The page needs the 50 newest posts, each with its author's name and number of comments. We built it four ways:

1. **N+1:** get 50 posts, then for each post, one query for its author and one for its comments. 101 queries.
2. **N+1 in parallel:** the same 101 queries, but fired with `Promise.all` over a pool of 10 connections.
3. **Batched:** get 50 posts, then *one* query for all their authors (`WHERE id = ANY($1)`) and *one* for all their comments. 3 queries.
4. **One query:** a single SQL statement with a `JOIN` for the author and a subquery for the count.

To see the effect of the network, a tiny TCP proxy between the app and Postgres held every packet for a fixed delay in each direction. We ran each version 15 times and report the median. Repeat runs moved the numbers by a few percent, never the order. All four returned exactly the same rows.

The N+1 version, in plain `pg`:

```javascript
const posts = (await db.query(
  "select id, author_id, title from posts order by created_at desc limit 50")).rows;
for (const p of posts) {
  p.author = (await db.query("select name from authors where id = $1", [p.author_id])).rows[0].name;
  p.comments = (await db.query("select body from comments where post_id = $1", [p.id])).rows.length;
}
```

## The results

> **Short answer:** On the same machine, N+1 took 12.9 ms against 0.6 ms for one query. With 2 ms of round-trip time it took 244 ms; with 10 ms it took over a second. The single query stayed at about one round trip.

| Approach | Queries | Local | +2 ms RTT | +10 ms RTT |
|---|---|---|---|---|
| N+1 (one query per row) | 101 | 12.9 ms | 243.7 ms | 1,053.2 ms |
| N+1, in parallel (pool of 10) | 101 | 5.3 ms | 29.3 ms | 118.2 ms |
| Batched (`WHERE id = ANY`) | 3 | 1.2 ms | 7.7 ms | 31.7 ms |
| One query (`JOIN` + subquery) | 1 | 0.6 ms | 3.0 ms | 10.9 ms |

![Bar chart of page load time with 10 milliseconds of round trip time: N+1 takes 1053 ms, parallel N+1 118 ms, batched 32 ms and one query 11 ms.](/blog-images/n-plus-one-queries-measured/results.svg)

Three things to take from that table.

**Time scales with round trips, not with work.** With 2 ms added per round trip, N+1 took 244 ms: about 2.4 ms per query, which is almost entirely waiting for the network. With 10 ms, it took 1,053 ms, about 10.4 ms per query. The database did the same tiny amount of work in every row; only the number of round trips changed. The single query took about one round trip (3.0 ms and 10.9 ms) whatever the latency.

**"It is fast locally" proves nothing.** On localhost the round trip is a few microseconds, so N+1 cost only 12.9 ms. That hides the problem in development and on CI. Production databases are rarely on the same machine: a database in another availability zone, a managed database service, or a serverless function talking to a database in another region all add real milliseconds to every round trip.

**Parallel N+1 is a band-aid.** Firing the 101 queries at once over 10 connections cut the 10 ms case from 1,053 ms to 118 ms. But the database still ran 101 queries, and each page view now holds 10 connections instead of 1. Under real traffic that exhausts the connection pool and moves the bottleneck to the database. Batching got to 32 ms with 3 queries and one connection.

![Timeline: N+1 sends 101 queries one after another, each waiting a full round trip; the batched version sends 3; the single query sends 1.](/blog-images/n-plus-one-queries-measured/round-trips.svg)

## Fix 1: batch with IN / ANY

> **Short answer:** Collect the IDs from the first query, then fetch all related rows in one query with `WHERE id IN (...)` (or `= ANY($1)` in Postgres), and match them up in code.

```javascript
const posts = (await db.query(
  "select id, author_id, title from posts order by created_at desc limit 50")).rows;
const authorIds = [...new Set(posts.map((p) => p.author_id))];
const authors = (await db.query("select id, name from authors where id = any($1)", [authorIds])).rows;
const nameById = new Map(authors.map((a) => [a.id, a.name]));
for (const p of posts) p.author = nameById.get(p.author_id);
```

This is two or three queries however long the list is, and it is what most ORMs do when you ask for eager loading. It also works across services: if authors live in another service, call its "get many by IDs" endpoint once instead of once per post.

## Fix 2: one query with a JOIN

> **Short answer:** Let the database combine the data: `JOIN` for one-to-one relations, and a subquery, `GROUP BY` or a JSON aggregate for one-to-many.

```sql
select p.id, p.title, a.name as author,
       (select count(*) from comments c where c.post_id = p.id)::int as comments
from (select * from posts order by created_at desc limit 50) p
join authors a on a.id = p.author_id
order by p.created_at desc;
```

One round trip, and the database uses the indexes on `author_id` and `post_id`. The one trap with JOINs is one-to-many relations: joining posts to comments directly repeats each post once per comment, which can multiply the rows you send over the network. A subquery (as above), `GROUP BY`, or aggregating children into a JSON array avoids that.

## What Prisma actually sends

ORMs are where N+1 usually comes from, so we pointed Prisma 6.19.3 at the same database with query logging on and counted the SQL statements for each style.

**`include` does not cause N+1.** Fetching 50 posts with `include: { author: ... , _count: { select: { comments: true } } }` sent **2** queries: one for the posts (with the comment count computed in the same statement) and one for the authors with `WHERE "authors"."id" IN ($1, $2, ...)`. That matches [Prisma's query optimization docs](https://www.prisma.io/docs/orm/v6/prisma-client/queries/query-optimization-performance): "This only results in two SQL queries - one to get users, and one to get posts."

**`relationLoadStrategy: "join"` makes it one query.** With it, Prisma sent **1** statement that builds the author and the count with JSON functions inside the database. The docs again: setting it to `"join"` ensures "that only one query is executed against the database." In Prisma 6.19.3 this still needs the `relationJoins` preview feature in the generator block. Without it, we got `Unknown argument relationLoadStrategy`. With the flag on and no strategy given, our `include` also ran as a single query.

**A loop of `findUnique` is N+1, unless you run the calls together.** A `for` loop that awaited `db.authors.findUnique(...)` for each of the 50 posts sent **51** queries. The same 50 calls inside `Promise.all` sent **1**: Prisma "automatically batches `findUnique()` queries that occur in the same tick" into a single `IN` query.

**`findFirst` is not batched.** The same `Promise.all` with `findFirst` instead of `findUnique` sent **50** queries. The docs only promise batching for `findUnique`, and only for simple equality filters on scalar fields.

| Prisma code | SQL queries for 50 posts |
|---|---|
| `findMany` with `include` | 2 |
| `findMany` with `include` and `relationLoadStrategy: "join"` | 1 |
| `for` loop awaiting `findUnique` per post | 51 |
| `Promise.all` of 50 `findUnique` | 1 |
| `Promise.all` of 50 `findFirst` | 50 |

## Fix 3: a DataLoader, for when you cannot see the whole list

> **Short answer:** When the code that needs related data runs separately for each item (a GraphQL resolver, a component, a function deep in the call stack), a **DataLoader** collects all the lookups made in the same tick and sends them as one batched query.

GraphQL is the classic case. The resolver for `Post.author` runs once per post, and it has no idea there are 49 other posts. A DataLoader sits between the resolver and the database: each `load(id)` call joins a queue, and at the end of the tick the queue is sent as one query. This is the same trick Prisma uses for `findUnique`.

Here is a working DataLoader in about 20 lines, with a fake database that prints every query:

```javascript-run
// A tiny DataLoader: collect every load(id) made in the same tick,
// then fetch them all with ONE query. This is the trick GraphQL servers
// (and Prisma's findUnique batching) use to avoid N+1 queries.
const authorsTable = new Map([[1, "Asha"], [2, "Ben"], [3, "Chen"]]);
let queryCount = 0;

// Pretend database call: one round trip, however many ids it gets.
async function fetchAuthors(ids) {
  queryCount++;
  console.log(`  query ${queryCount}: SELECT * FROM authors WHERE id = ANY([${ids}])`);
  return ids.map((id) => authorsTable.get(id));
}

function createLoader(batchFn) {
  let queue = [];
  return function load(id) {
    return new Promise((resolve) => {
      queue.push({ id, resolve });
      if (queue.length === 1) {
        // Wait until the current tick's synchronous code has queued every load.
        queueMicrotask(async () => {
          const batch = queue;
          queue = [];
          const ids = [...new Set(batch.map((b) => b.id))];
          const rows = await batchFn(ids);
          const byId = new Map(ids.map((id, i) => [id, rows[i]]));
          for (const b of batch) b.resolve(byId.get(b.id));
        });
      }
    });
  };
}

const posts = [
  { title: "Retries", authorId: 1 }, { title: "Tokens", authorId: 2 },
  { title: "CORS", authorId: 1 },    { title: "CLS", authorId: 3 },
  { title: "Indexes", authorId: 2 },
];

(async () => {
  console.log("Naive loop (one query per post):");
  queryCount = 0;
  for (const p of posts) p.author = (await fetchAuthors([p.authorId]))[0];
  console.log(`  -> ${queryCount} queries for ${posts.length} posts`);
  console.log();

  console.log("With a loader (all loads in the same tick):");
  queryCount = 0;
  const loadAuthor = createLoader(fetchAuthors);
  const names = await Promise.all(posts.map((p) => loadAuthor(p.authorId)));
  console.log(`  -> ${queryCount} query for ${posts.length} posts: ${names.join(", ")}`);
  console.log();

  console.log("With a loader but awaiting inside the loop (no batching):");
  queryCount = 0;
  const loadAgain = createLoader(fetchAuthors);
  for (const p of posts) await loadAgain(p.authorId);
  console.log(`  -> ${queryCount} queries: awaiting each load one by one defeats the batching`);
})();
```

Output:

```text
Naive loop (one query per post):
  query 1: SELECT * FROM authors WHERE id = ANY([1])
  query 2: SELECT * FROM authors WHERE id = ANY([2])
  query 3: SELECT * FROM authors WHERE id = ANY([1])
  query 4: SELECT * FROM authors WHERE id = ANY([3])
  query 5: SELECT * FROM authors WHERE id = ANY([2])
  -> 5 queries for 5 posts

With a loader (all loads in the same tick):
  query 1: SELECT * FROM authors WHERE id = ANY([1,2,3])
  -> 1 query for 5 posts: Asha, Ben, Asha, Chen, Ben

With a loader but awaiting inside the loop (no batching):
  query 1: SELECT * FROM authors WHERE id = ANY([1])
  query 2: SELECT * FROM authors WHERE id = ANY([2])
  query 3: SELECT * FROM authors WHERE id = ANY([1])
  query 4: SELECT * FROM authors WHERE id = ANY([3])
  query 5: SELECT * FROM authors WHERE id = ANY([2])
  -> 5 queries: awaiting each load one by one defeats the batching
```

The last case is worth remembering: a loader only batches calls made in the same tick. If your code awaits each lookup before starting the next, nothing is waiting in the queue to batch with, and you are back to N+1. That is exactly why the `for` loop of `findUnique` above sent 51 queries.

In production, use the [`dataloader`](https://github.com/graphql/dataloader) package rather than writing your own. It adds per-request caching and handles errors per key.

## How to spot N+1 before users do

N+1 hides from the usual tools: no single query is slow, so slow-query logs and per-query dashboards stay quiet. Look at query *counts* instead.

- **Log queries per request in development.** Most ORMs can log every query (Prisma's `log: ["query"]`, Django's `connection.queries`). Dozens of near-identical lines for one page load is the giveaway.
- **Group by query shape.** Strip out the literal values and count how often each shape runs. Postgres does this for you in the `pg_stat_statements` extension: a cheap query with a huge `calls` count is a likely N+1.
- **Use tracing.** An APM or OpenTelemetry trace of one request shows a staircase of 100 tiny database spans.
- **Assert on it in tests.** Count queries in an integration test for important endpoints, so a change that adds a lazy load fails CI.

Here is the "group by shape" idea as a small runnable tracker:

```javascript-run
// Catch N+1 in development: count queries per request, grouped by "shape"
// (the SQL with its literal values removed), and warn when one shape repeats.
function shapeOf(sql) {
  return sql.replace(/'[^']*'/g, "?").replace(/\b\d+\b/g, "?").replace(/\s+/g, " ").trim();
}

function createQueryTracker({ warnAt = 10 } = {}) {
  const counts = new Map();
  return {
    record(sql) { const s = shapeOf(sql); counts.set(s, (counts.get(s) || 0) + 1); },
    report(route) {
      const total = [...counts.values()].reduce((a, b) => a + b, 0);
      console.log(`${route}: ${total} queries`);
      for (const [shape, n] of counts) {
        if (n >= warnAt) console.log(`  WARNING possible N+1: ran ${n} times -> ${shape}`);
      }
    },
  };
}

// Simulate the queries one request made.
const tracker = createQueryTracker();
tracker.record("SELECT id, author_id FROM posts ORDER BY created_at DESC LIMIT 50");
for (let id = 1; id <= 50; id++) tracker.record(`SELECT name FROM authors WHERE id = ${(id * 7) % 23}`);
for (let id = 1; id <= 50; id++) tracker.record(`SELECT body FROM comments WHERE post_id = ${id}`);
tracker.record("SELECT count(*) FROM notifications WHERE user_id = 42");
tracker.report("GET /feed");
```

Output:

```text
GET /feed: 102 queries
  WARNING possible N+1: ran 50 times -> SELECT name FROM authors WHERE id = ?
  WARNING possible N+1: ran 50 times -> SELECT body FROM comments WHERE post_id = ?
```

## Common mistakes

- **Accessing a relation inside a loop with a lazy-loading ORM.** `for post in posts: post.author.name` looks harmless and runs one query per post.
- **Trusting local timings.** On localhost N+1 cost 13 ms; with a 10 ms round trip it cost over a second.
- **"Fixing" it with `Promise.all`.** It hides the latency and keeps all the queries, plus it ties up connections.
- **Awaiting inside a loop when using a loader or `findUnique` batching.** Batching only works when the calls are made together.
- **Joining a one-to-many relation and selecting everything.** You can swap N+1 queries for one query that returns far too many rows.
- **Eager loading everything "just in case".** Fetching relations a page does not use wastes database work and memory. Load what the page needs.

## How to answer this in an interview

"What is the N+1 problem and how do you fix it?" A strong answer:

1. **Define it:** one query for a list, then one more query per item, usually from lazy loading in an ORM or a resolver per item in GraphQL.
2. **Explain why it hurts:** each query pays a full network round trip, so total time is about the number of queries times the round-trip time. Our 101 queries took 13 ms locally and over a second with a 10 ms round trip.
3. **Give the fixes:** eager loading (`include`, `JOIN`), batching with `WHERE id IN (...)`, or a DataLoader when each item is resolved separately.
4. **Mention the trade-off:** a JOIN on a one-to-many relation can duplicate rows; separate batched queries avoid that.
5. **Say how you would find it:** query counts per request, `pg_stat_statements`, tracing, and tests that assert a maximum query count.

Follow-ups to expect: "Why not just run the queries in parallel?" (same number of queries, more connections, and the database becomes the bottleneck). "How does DataLoader know what to batch?" (it collects every `load` call made in the same tick of the event loop and sends them together). "Is a JOIN always better than two queries?" (no: for one-to-many relations, two queries can send less data).

## Cheat sheet

| Question | Answer |
|---|---|
| What is N+1? | 1 query for a list, plus 1 per item. |
| Why is it slow? | Every query costs a network round trip; time is about queries × RTT. |
| Our numbers (10 ms RTT) | N+1: 1,053 ms. Batched: 32 ms. One query: 11 ms. |
| Quick fix | Collect IDs, fetch related rows with `WHERE id IN (...)` / `= ANY($1)`. |
| Single round trip | `JOIN`, a subquery, or JSON aggregation. |
| Prisma `include` | 2 queries (posts, then `IN` for the relation). |
| Prisma `relationLoadStrategy: "join"` | 1 query; needs the `relationJoins` preview flag in 6.19.3. |
| Prisma `findUnique` in `Promise.all` | Batched into 1 query. `findFirst` is not. |
| GraphQL | Use a DataLoader per request. |
| Is `Promise.all` a fix? | No. Same query count, more connections. |
| How to detect | Query count per request, `pg_stat_statements`, traces, tests. |
