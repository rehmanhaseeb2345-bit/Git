# Status and differences

See what has changed, and where the changes are.

## What is it?

git status is an overview of your working files and staging. git diff shows the actual changed lines. The important question is not just “what changed?” but “which two versions am I comparing?”

## How it works

Imagine three versions of page.txt: HEAD says Welcome, staging says Hello and your working file says Hello again. git diff compares staging with the working file, so it shows Hello being replaced by Hello again. git diff --staged compares HEAD with staging, so it shows Welcome becoming Hello. git diff HEAD compares HEAD with the working file and shows Welcome becoming Hello again.

In a diff, lines starting with - are removed from the older version; + marks added lines in the newer version. Other lines give context. The file headers and @@ lines identify the file and location.

![Each connector joins the two versions compared by that command. The example shows the old and new lines for the unstaged change.](../assets/diagrams/status-and-diff.svg)

*Each connector joins the two versions compared by that command. The example shows the old and new lines for the unstaged change.*

> [!IMPORTANT]
> Regular git diff does not display the content of untracked files. Check git status so new files are not overlooked.

## Common commands

| Command | What it does |
|---|---|
| `git status --short` | Compact summary of staged and unstaged changes. |
| `git diff` | Compare staging with working files. |
| `git diff --staged` | Compare HEAD with staging (next commit changes). |
| `git diff HEAD` | Compare HEAD with working files. |
| `git diff HEAD~1 HEAD` | Compare two saved commits. |

**Related:** [Working files and staging](working-directory-and-staging.md) · [Commits](commits.md)

**References:** [git-status](https://git-scm.com/docs/git-status) · [git-diff](https://git-scm.com/docs/git-diff)

[Back to index](../README.md)
