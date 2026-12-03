# Merging

Bring another branch’s work into the branch you are on.

## What is it?

A merge combines two lines of work. To bring feature into main, switch to main first and run git merge feature. The feature label does not move.

## How it works

Fast-forward: if main is still at B and feature has moved to C, Git can move main directly to C. No new commit is needed.

Three-way merge: if both branches have new commits, Git compares the two versions with their last shared commit (the common ancestor). It combines the changes and, if successful, normally saves a merge commit with two parents.

![A fast-forward moves a label; a three-way merge joins two lines of history.](../assets/diagrams/merging.png)

*A fast-forward moves a label; a three-way merge joins two lines of history.*

> [!IMPORTANT]
> Start with clean files. If Git stops at a conflict, resolve it before finishing or use git merge --abort. --ff-only refuses a merge that needs a merge commit; --no-ff creates a merge commit even when fast-forward is possible (unless already up to date).

## Common commands

| Command | What it does |
|---|---|
| `git switch main` | Choose the branch receiving the work. |
| `git merge feature` | Integrate feature into the current branch. |
| `git merge --ff-only feature` | Only allow a fast-forward. |
| `git merge --no-ff feature` | Keep a separate merge commit. |
| `git branch --merged` | List branches fully contained in HEAD. |
| `git branch --no-merged` | List branches not fully contained in HEAD. |
| `git merge --abort` | Try to cancel an unfinished merge. |

**Related:** [Branches](branches.md) · [Merge conflicts](merge-conflicts.md) · [Rebasing](rebasing.md) · [Squashing](squashing.md)

**References:** [git-merge](https://git-scm.com/docs/git-merge) · [git-branch](https://git-scm.com/docs/git-branch)

[Back to index](../README.md)
