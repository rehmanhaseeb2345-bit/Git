# Working files and staging

Choose exactly what goes into the next saved version.

## What is it?

The working directory (working tree) is the folder you edit. The staging area (also called the index) is a prepared picture of the files for your next commit. HEAD identifies the commit you are currently working from.

## How it works

After a commit, the three versions normally match. Edit page.txt and the working file changes, but staging still holds the older version. Run git add page.txt and the edited version is copied into staging. If you edit the file again, staging does not change until you add it again. A commit saves the staged version, not whatever happens to be on your screen.

An untracked file has not been added to Git. A tracked file is already known to Git in the current index, for example a file from the last commit or a new file you have added. It can be modified (working file differs from staging), staged (staging differs from HEAD), or both at once.

![Here the file was edited to Hello, staged, then edited again. The three areas each hold different content.](../assets/diagrams/working-directory-and-staging.svg)

*Here the file was edited to Hello, staged, then edited again. The three areas each hold different content.*

> [!IMPORTANT]
> Check git diff --staged before committing. git add . can include other changes under the current folder that you did not intend to save.

## Common commands

| Command | What it does |
|---|---|
| `git status` | Show what is untracked, staged or modified. |
| `git add page.txt` | Stage the current version of one file. |
| `git add -p` | Choose individual groups of changes to stage. |
| `git restore --staged page.txt` | Unstage changes back to HEAD; keep your working edits. |

**Related:** [Commits](commits.md) · [Status and differences](status-and-diff.md)

**References:** [git-add](https://git-scm.com/docs/git-add) · [git-status](https://git-scm.com/docs/git-status) · [git-restore](https://git-scm.com/docs/git-restore)

[Back to index](../README.md)
