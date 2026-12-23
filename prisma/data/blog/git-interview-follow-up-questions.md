---
slug: git-interview-follow-up-questions
title: "Git Interview Follow-Up Questions, Each One Run in a Real Repository"
excerpt: "Merge or rebase, reset modes, getting back a commit you just destroyed, why --force-with-lease can still overwrite a teammate, two dots vs three dots: eleven Git questions interviewers follow up on, each answered with what Git 2.43 actually did in a scratch repository."
tags: ["interview", "git", "version-control", "workflow", "tools"]
cover: /blog-images/git-interview-follow-up-questions/cover.png
---

Git questions come up in almost every developer interview, often as a warm-up: "What is the difference between merge and rebase?" Most people can answer that one. The follow-ups are harder, because they are about the times Git went wrong for someone: "You ran `reset --hard` by mistake. Is the work gone?" "Why is `--force-with-lease` safer than `--force`, and when is it not?"

So instead of answering from memory, we ran every question. Each answer below comes from a fresh repository on **Git 2.43**, created by a small shell script, with the commands and the output Git printed. Commit hashes are shortened, and when they appear they are from our run.

A few terms first:

- **Commit:** a snapshot of the files plus a pointer to its parent commit(s). Its id (the hash) is computed from all of that, including the parent and the timestamps, so change any of it and you get a different commit.
- **Branch:** just a movable name that points at one commit. `main` and `feature` are labels, not containers.
- **HEAD:** the commit (usually via a branch) you currently have checked out.
- **Working tree / index:** the files on disk, and the staging area that `git add` writes to. The next commit is made from the index.

## 1. Merge or rebase?

> **Short answer:** Both bring one branch's changes into another. Merge keeps both histories and adds a merge commit. Rebase replays your commits on top of the other branch, creating *new* commits with new hashes and a straight line of history.

Starting point: `main` has commits A, B, C, and `feature` split off after B with commits D and E.

```text
$ git merge feature          (on main)
*   Merge branch 'feature'
|\
| * E
| * D
* | C
|/
* B
* A

$ git rebase main            (on feature, instead)
* E
* D
* C
* B
* A
```

The detail that matters in the follow-up: before the rebase, D and E were `8533d39` and `aa0750f`. After it, they were `9248395` and `a309499`. Same messages, same changes, different commits, because their parent changed. That is why the usual rule is **do not rebase commits other people already have**: their copies still point at the old D and E, and the next pull mixes old and new versions of the same work.

![The same two feature commits shown twice: merged into main with a merge commit, and rebased onto main as two new commits with new hashes in a straight line.](/blog-images/git-interview-follow-up-questions/merge-rebase.svg)

## 2. What do `reset --soft`, `--mixed` and `--hard` do?

> **Short answer:** All three move the current branch to another commit. `--soft` leaves your changes staged, `--mixed` (the default) leaves them in your files but unstaged, and `--hard` throws them away.

We made commits A, B and C, then ran `git reset --<mode> HEAD~1` in three separate copies:

| Mode | HEAD afterwards | `git status --porcelain` | Meaning |
|---|---|---|---|
| `--soft` | B | `M  app.txt` | C's change is staged, ready to commit again |
| `--mixed` | B | ` M app.txt` | C's change is in the file, not staged |
| `--hard` | B | (nothing) | C's change is gone from the files and index |

Note the position of the `M`: first column means staged, second column means changed but not staged. `--soft HEAD~1` followed by `git commit` is the classic way to squash or rewrite your last commit.

## 3. I ran `reset --hard` by mistake. Is my work gone?

> **Short answer:** Committed work is not gone: `git reflog` lists where HEAD has been, and you can reset back to it. Uncommitted changes that were never staged are gone. Staged content survives as a "dangling" object you can dig out with `git fsck`.

We committed C ("important work"), then ran `git reset --hard HEAD~2`. `git log` now showed only A. But the reflog still had everything:

```text
$ git reflog -4
HEAD@{0} reset: moving to HEAD~2
HEAD@{1} commit: C
HEAD@{2} commit: B
HEAD@{3} commit (initial): A

$ git reset --hard HEAD@{1}
$ git log --format=%s
C
B
A
```

The **reflog** is a local log of every position HEAD and each branch has had. It is not shared when you push, and by default old entries expire after a while, so it is a safety net for recent mistakes, not a backup.

Uncommitted work is another story. We added a line, staged it, added a second line without staging, and ran `git reset --hard`. Both lines were gone from the file. But `git fsck --lost-found` found one dangling blob, and it contained the **staged** version ("never committed"). The unstaged second line existed nowhere: Git had never stored it. So the habit `git add` early, even without committing, does give you a way back.

## 4. What is a detached HEAD, and can I lose work there?

> **Short answer:** It means HEAD points at a commit directly instead of at a branch. You can commit there, but those commits belong to no branch, and when you switch away Git warns you that you are leaving them behind.

We ran `git switch --detach HEAD~1`, made a commit, and switched back to `main`. Git printed:

```text
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  <hash> X

If you want to keep it by creating a new branch, this may be a good time
to do so with:

 git branch <new-branch-name> <hash>
```

The commit is not deleted at that moment: it is still in the reflog, and `git branch rescue <hash>` keeps it for good. Detached HEAD is normal when you check out a tag, during a rebase, or in CI; it only becomes a problem if you do real work there and forget to name it.

## 5. How do I undo a commit that is already pushed?

> **Short answer:** `git revert <commit>`. It adds a new commit that undoes the old one, so history only moves forward and nobody else has to fix their copy. `reset` rewrites history and should be kept for commits nobody else has.

We committed A, then B (which added `bug.txt`), then C, and ran `git revert --no-edit HEAD~1`:

```text
$ git log --format=%s
Revert "B"
C
B
A
```

`bug.txt` was gone from the files, C was untouched, and B is still in history, which is what you want on a shared branch: anyone can see what happened and when. Reverting a merge commit needs `-m 1` to say which parent's side to keep; that is a common follow-up.

## 6. `--force` vs `--force-with-lease`: when does the lease fail to protect you?

> **Short answer:** `--force-with-lease` refuses to overwrite the remote if it has moved since you last *fetched*. So if you run a plain `git fetch` (or your editor does it for you) and then force-push without looking, the lease passes and you overwrite your teammate anyway. `--force-if-includes` closes that gap.

The setup: a shared remote. I push A and B. A teammate pushes commit T on top. I, not having seen T, amend B and want to force-push.

```text
$ git push --force-with-lease origin main
 ! [rejected]        main -> main (stale info)
```

Good: my last known remote state was B, the remote is now at T, so the lease refused. Now the trap:

```text
$ git fetch
$ git push --force-with-lease origin main
 + aaf44d4...6b71e4a main -> main (forced update)
```

The remote now held only "B amended" and A. **The teammate's commit T was gone.** The fetch updated my `origin/main` to T, so as far as the lease could tell, I had "seen" T, even though I never looked at it or included it.

Adding `--force-if-includes` (available since [Git 2.30](https://www.kernel.org/pub/software/scm/git/docs/RelNotes/2.30.0.adoc)) checks that the remote commit is actually part of what you are pushing. Same scenario, after the same `git fetch`:

```text
$ git push --force-with-lease --force-if-includes origin main
 ! [rejected]        main -> main (remote ref updated since checkout)
```

T survived. If you force-push often (after rebasing your own feature branch), make the safe version your habit or an alias. Plain `--force` would of course have overwritten T in every case.

![A remote branch with a teammate commit on top: plain force and force-with-lease after a fetch both replace it, while force-with-lease plus force-if-includes refuses.](/blog-images/git-interview-follow-up-questions/force.svg)

## 7. Why does `git pull` stop and ask me to choose?

> **Short answer:** A pull is a fetch plus a merge or rebase. When your branch and the remote have both moved, Git needs to know which. With no configuration, Git 2.43 refused to guess and exited with an error.

My local `main` had a new commit M, and the remote had a new commit T. A plain `git pull`:

```text
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
...
exit: 128
```

The fetch part succeeded; only the integration step was refused. The fix is to choose once: `git config pull.rebase false` (merge), `pull.rebase true` (rebase your local commits on top), or `pull.ff only` (only allow pulls that need neither, and fail otherwise). Many teams pick `pull.rebase true` for feature branches so history stays linear without merge commits like "Merge branch main of origin".

## 8. Does `git stash` save new files?

> **Short answer:** Not by default. `git stash` saves changes to tracked files only; a new, untracked file stays where it is. Use `git stash -u` to include it.

We edited `app.txt` and created `new.txt`, then ran `git stash`. Afterwards `git status` still showed `?? new.txt`. After `git stash pop` and `git stash -u`, the working tree was completely clean. The surprise usually comes when you stash, switch branches, and find the "stashed" new file is still sitting there.

## 9. `main..feature` vs `main...feature`

> **Short answer:** In `git log`, two dots means "commits in feature that are not in main"; three dots means "commits in either one but not both". In `git diff` the meaning shifts: two dots compares the two branch tips, three dots compares feature against the point where it split from main, which is what a pull request shows.

`main` and `feature` split after B; feature added F1 and F2, main added M1.

| Command | Result |
|---|---|
| `git log main..feature` | F2 F1 |
| `git log feature..main` | M1 |
| `git log main...feature` | M1 F2 F1 |
| `git diff --name-only main..feature` | `f.txt m.txt` |
| `git diff --name-only main...feature` | `f.txt` |

The two-dot diff listed `m.txt`, a file only *main* changed, because it compares the two tips directly. The three-dot diff showed only feature's own change. When someone asks "what does this branch change?", the answer is three dots for diff and two dots for log.

Here is the set logic as a runnable model of the same graph. It reaches the same answers as Git, plus the **merge base**, the commit where the branches split:

```javascript-run
// A tiny model of Git history: each commit points to its parent(s).
// This is the same graph as test 9: main and feature split after B.
const parents = {
  A: [],
  B: ["A"],
  F1: ["B"],
  F2: ["F1"],
  M1: ["B"],
};
const branches = { main: "M1", feature: "F2" };

// Every commit reachable from a starting commit by following parents.
function reachable(start) {
  const seen = new Set();
  const stack = [start];
  while (stack.length) {
    const c = stack.pop();
    if (seen.has(c)) continue;
    seen.add(c);
    stack.push(...parents[c]);
  }
  return seen;
}

// git log X..Y : reachable from Y but not from X
function twoDots(x, y) {
  const fromX = reachable(branches[x]);
  return [...reachable(branches[y])].filter((c) => !fromX.has(c));
}

// git log X...Y : reachable from either one but not from both
function threeDots(x, y) {
  const a = reachable(branches[x]);
  const b = reachable(branches[y]);
  return [...new Set([...a, ...b])].filter((c) => !(a.has(c) && b.has(c)));
}

// git merge-base X Y : the newest commit both can reach (good enough for this graph)
function mergeBase(x, y) {
  const a = reachable(branches[x]);
  const common = [...reachable(branches[y])].filter((c) => a.has(c));
  return common.find((c) => !common.some((d) => d !== c && reachable(d).has(c)));
}

console.log("main..feature  ", twoDots("main", "feature").sort().join(" "));
console.log("feature..main  ", twoDots("feature", "main").sort().join(" "));
console.log("main...feature ", threeDots("main", "feature").sort().join(" "));
console.log("merge-base     ", mergeBase("main", "feature"));
```

Output:

```text
main..feature   F1 F2
feature..main   M1
main...feature  F1 F2 M1
merge-base      B
```

## 10. What happens if I cherry-pick a commit and later merge the branch?

> **Short answer:** Cherry-pick copies a commit as a new commit with a new hash. When the branch is merged later, Git usually applies the same change without conflict, but history now contains the change twice.

We committed "Fix" on `feature`, cherry-picked it onto `main` (which had moved on), and later merged `feature`:

```text
Fix on feature: 49daa06  Fix on main: 9b46661

*   Merge branch 'feature'
|\
| * F2
| * Fix
* | Fix
* | M
|/
* A
```

The merge was clean, because both sides made the identical change. But there are now two "Fix" commits, which is confusing in `git log` and can cause real conflicts if the fix is later edited on one side. Cherry-pick is the right tool for backporting a fix to a release branch that will never be merged back; for branches that will be merged anyway, just merge.

## 11. How do you find which commit introduced a bug?

> **Short answer:** `git bisect`. You mark one good and one bad commit, and Git binary-searches the commits between them. With a test command, `git bisect run` does it automatically.

We made 20 commits where commit 13 introduced the "bug", and gave bisect a command that exits 0 when the code is good:

```text
$ git bisect start HEAD HEAD~19
$ git bisect run sh -c 'grep -q good state.txt'
...
7bd8d36... is the first bad commit
    commit 13
bisect found first bad commit
```

It needed **5** test runs to search 19 commits, because each run halves the range. On 1,000 commits it would need about 10. The follow-up is often "what if a commit does not build?": the test script can exit with code 125 to tell bisect to skip that commit.

## Cheat sheet

| Question | One-line answer |
|---|---|
| Merge or rebase? | Merge keeps history and adds a merge commit; rebase rewrites your commits with new hashes |
| `reset` modes | `--soft` keeps changes staged, `--mixed` keeps them unstaged, `--hard` discards them |
| Lost commits after `reset --hard` | `git reflog`, then `git reset --hard HEAD@{n}` |
| Lost uncommitted changes | Unstaged: gone; staged: `git fsck --lost-found` |
| Detached HEAD | Commits belong to no branch; `git branch <name> <hash>` keeps them |
| Undo a pushed commit | `git revert`, not `reset` |
| Safe force-push | `--force-with-lease --force-if-includes` |
| `git pull` refuses | Set `pull.rebase` or `pull.ff` once |
| Stash new files | `git stash -u` |
| `..` vs `...` | log: not-in vs either-not-both; diff: tips vs since the split |
| Cherry-pick then merge | Clean, but the change appears twice in history |
| Find the bad commit | `git bisect run <test>` |

For more practice in the same format, see the [SQL](/blog/sql-interview-follow-up-questions), [Node.js](/blog/nodejs-interview-follow-up-questions) and [CSS](/blog/css-interview-follow-up-questions) follow-up questions.
