# Ignoring files (.gitignore)

Keep local-only or generated files out of new commits.

## What is it?

A .gitignore file tells Git which untracked paths to leave alone. It is useful for files created automatically, local settings, dependency folders and secrets that should not be saved in project history.

## How it works

Put one pattern per line in .gitignore. For example, *.log matches log files, node_modules/ matches directories with that name, and /local.json matches the file at that ignore file’s directory root. A ! pattern can cancel an earlier match, unless an excluded parent prevents it. Rules nearer the file can override parent rules; the last matching rule at the same level wins.

Git continues tracking a file it already knows, even if it matches a new ignore rule. To stop tracking debug.log while keeping it on disk, add the rule, then use git rm --cached debug.log and commit the removal with .gitignore.

![Only files not already tracked are filtered by the rules. The tracked debug.log is not ignored until you remove it from the index. Commit that removal to make it part of history.](../assets/diagrams/gitignore.svg)

*Only files not already tracked are filtered by the rules. The tracked debug.log is not ignored until you remove it from the index. Commit that removal to make it part of history.*

> [!IMPORTANT]
> Ignoring a secret does not erase it from earlier commits. If a real key or password was committed, revoke or rotate it immediately. Never rely on .gitignore as a security boundary.

## Common commands

| Command | What it does |
|---|---|
| `git status --ignored` | Include ignored files in the status report. |
| `git check-ignore -v cache.log` | Show the ignore rule that matched a file. |
| `git rm --cached debug.log` | Stage removal from Git while keeping the local file. |
| `git add .gitignore` | Include the shared rules in the next commit. |

**Related:** [Repositories](repositories.md) · [Moving and removing files](moving-and-removing-files.md)

**References:** [gitignore](https://git-scm.com/docs/gitignore) · [git-check-ignore](https://git-scm.com/docs/git-check-ignore) · [git-rm](https://git-scm.com/docs/git-rm)

[Back to index](../README.md)
