# Commits

A saved version you can identify and return to later.

## What is it?

A commit is a snapshot of the tracked project as prepared in staging. It records an ID (often called a hash), a message describing the change, author and time information, and a link to its parent commit. The first commit has no parent; a merge commit can have more than one.

## How it works

Picture a chain of saved versions. Commit B points back to A; the next commit C points back to B. Git saves the new snapshot and advances the current branch label to C. Earlier commits stay in the history. A commit records a full snapshot, not just the changed lines, although Git avoids duplicating identical file content.

A good commit has one clear purpose (an atomic commit), for example fixing the login button rather than mixing a login fix and an unrelated layout redesign. A useful message tells you what changed.

![The prepared Hello again version becomes C. Its parent is B, so Git can follow the history back to A.](../assets/diagrams/commits.svg)

*The prepared Hello again version becomes C. Its parent is B, so Git can follow the history back to A.*

> [!IMPORTANT]
> Use git status and git diff --staged before committing. A commit saves locally; pushing is a separate action.

## Common commands

| Command | What it does |
|---|---|
| `git add page.txt` | Prepare the version of page.txt to commit. |
| `git commit -m "Update greeting"` | Save the staged snapshot with a message. |
| `git commit -am "Update greeting"` | Stage modified/deleted tracked files and commit; not new untracked files. |
| `git show HEAD` | Inspect the current commit and its changes. |

**Related:** [Working files and staging](working-directory-and-staging.md) · [HEAD](head.md)

**References:** [git-commit](https://git-scm.com/docs/git-commit) · [git-show](https://git-scm.com/docs/git-show) · [Git-Basics-Recording-Changes-to-the-Repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)

[Back to index](../README.md)
