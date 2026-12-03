# Rebasing

Move the starting point of your work without moving the other branch.

## What is it?

Imagine you started feature at A, then main gained B while you saved C and D. Rebasing feature onto main takes the changes from C and D and applies them again, one at a time, after B.

## How it works

Git normally creates new commits C′ and D′ with new IDs because their parent commits have changed. The feature label moves to D′; main stays at B. A merge instead connects the two existing lines without recreating their commits.

If a replayed change conflicts, Git pauses at that commit. Fix the affected files, stage them and continue. Git can pause again for later commits.

![The same feature changes are replayed after B. C′ and D′ are new commits, not the original C and D.](../assets/diagrams/rebasing.svg)

*The same feature changes are replayed after B. C′ and D′ are new commits, not the original C and D.*

> [!IMPORTANT]
> Rebase your own unpublished work by default. Rewriting commits that other people rely on can make their history diverge. --skip drops the current replayed change; use it only if you know that change is unnecessary.

## Common commands

| Command | What it does |
|---|---|
| `git switch feature` | Select the branch whose history will be rebuilt. |
| `git rebase main` | Replay feature work on top of main. |
| `git status` | Check progress or unresolved files. |
| `git add page.txt` | Stage a conflict resolution. |
| `git rebase --continue` | Resume after resolving conflicts. |
| `git rebase --abort` | Return to the state before the rebase. |
| `git rebase --skip` | Skip the current commit’s change. |

**Related:** [Branches](branches.md) · [Merging](merging.md) · [Merge conflicts](merge-conflicts.md) · [Squashing](squashing.md)

**References:** [git-rebase](https://git-scm.com/docs/git-rebase)

[Back to index](../README.md)
