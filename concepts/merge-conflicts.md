# Merge conflicts

Choose the final content when Git cannot combine changes safely.

## What is it?

A conflict happens when Git cannot decide how to combine changes automatically. For example, two branches replace the same line of page.txt with different text. Git pauses and leaves you to choose the result.

## How it works

During a normal merge, the text between `<<<<<<< HEAD` and `=======` is from the current branch. The text between `=======` and `>>>>>>> feature` is from the incoming branch. Edit the file to contain the text you actually want, then remove all marker lines. A conflict can also involve deleted or renamed files, not just text.

Run git status to find unresolved files. After editing, stage each fixed file with git add and finish the operation.

![Both branches change the same line. Git shows both choices; you write the final line and stage it.](../assets/diagrams/merge-conflicts.svg)

*Both branches change the same line. Git shows both choices; you write the final line and stage it.*

> [!IMPORTANT]
> Check git status to identify whether you are merging or rebasing. During rebase the two sides have different meanings: HEAD is the history being built, and the other side is the commit being replayed. Never blindly choose ours or theirs.

## Common commands

| Command | What it does |
|---|---|
| `git status` | Find unresolved files and the operation in progress. |
| `git add page.txt` | Mark the edited file as resolved. |
| `git merge --continue` | Finish an in-progress merge after resolving all files. |
| `git merge --abort` | Try to cancel an unfinished merge. |
| `git rebase --continue` | Resume a rebase after resolving and staging. |
| `git rebase --abort` | Cancel a rebase and return to its start. |

**Related:** [Merging](merging.md) · [Rebasing](rebasing.md) · [Status and differences](status-and-diff.md)

**References:** [git-merge](https://git-scm.com/docs/git-merge) · [git-rebase](https://git-scm.com/docs/git-rebase) · [git-status](https://git-scm.com/docs/git-status)

[Back to index](../README.md)
