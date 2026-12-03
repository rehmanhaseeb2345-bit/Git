# Stashing

Put unfinished edits aside temporarily, then bring them back.

## What is it?

A stash is a temporary place for work you have not committed. Suppose you are editing page.txt on feature but need to switch to main for an urgent fix. A stash can put those edits aside so you can work with clean tracked files.

## How it works

git stash push saves changes to tracked files (including staged edits) and returns them to the current commit’s version. Use -u to include new, untracked files; ignored files are excluded unless you use -a. After switching back, apply restores the saved changes while keeping the stash entry; pop applies and removes it if successful.

A stash can be applied on another branch, but the edits may conflict with its current files. Use --index with apply or pop if you need to try restoring the original staged state.

![The edits move to a local shelf; later, apply or pop brings them back into your working files.](../assets/diagrams/stashing.svg)

*The edits move to a local shelf; later, apply or pop brings them back into your working files.*

> [!IMPORTANT]
> A stash is local and temporary, not a substitute for commits or a backup. If pop conflicts, the stash remains. Inspect the result before dropping it; dropping removes the stash entry.

## Common commands

| Command | What it does |
|---|---|
| `git stash push -m "WIP page"` | Save tracked edits with a useful name. |
| `git stash push -u` | Include untracked files too. |
| `git stash list` | List saved entries (newest is stash@{0}). |
| `git stash show -p stash@{0}` | Inspect the changes in one entry. |
| `git stash apply stash@{0}` | Restore edits and keep the entry. |
| `git stash pop` | Restore the newest entry; remove it on success. |
| `git stash drop stash@{0}` | Remove an entry after confirming it is no longer needed. |

**Related:** [Working files and staging](working-directory-and-staging.md) · [Branches](branches.md) · [Merge conflicts](merge-conflicts.md)

**References:** [git-stash](https://git-scm.com/docs/git-stash)

[Back to index](../README.md)
