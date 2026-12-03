# Branches

Work on separate changes without moving the main branch.

## What is it?

A branch is a movable name attached to a commit (a saved version of your project). When you commit on that branch, its name moves to the new commit. Other branch names stay where they are.

## How it works

Imagine main is at B. Create and switch to feature: both names now point to B. Save C on feature, and only feature moves forward. HEAD identifies your current branch. Switching back to main restores its tracked files, unless unsaved changes can be carried over or block the switch.

Use git diff main feature to compare their current versions. Use git log main..feature to see commits reachable from feature but not main.

![Both names start at B. A new commit on feature moves only feature; main stays at B.](../assets/diagrams/branches.png)

*Both names start at B. A new commit on feature moves only feature; main stays at B.*

> [!IMPORTANT]
> Before deleting a branch, switch away and check that the work you need is in the intended branch. The -d option checks whether it is merged into its upstream branch, or HEAD if no upstream is set. Avoid -D unless you intend to discard the branch name.

## Common commands

| Command | What it does |
|---|---|
| `git branch` | List local branches; * marks the current one. |
| `git branch feature` | Create a branch without switching. |
| `git switch feature` | Switch to an existing branch. |
| `git switch -c feature` | Create and switch in one step. |
| `git diff main feature` | Compare the files at both branch tips. |
| `git log main..feature` | List feature commits not reachable from main. |
| `git branch -d feature` | Delete a branch if Git considers it merged. |

**Related:** [HEAD](head.md) · [Commits](commits.md) · [Merging](merging.md)

**References:** [git-branch](https://git-scm.com/docs/git-branch) · [git-switch](https://git-scm.com/docs/git-switch) · [git-diff](https://git-scm.com/docs/git-diff) · [git-log](https://git-scm.com/docs/git-log)

[Back to index](../README.md)
