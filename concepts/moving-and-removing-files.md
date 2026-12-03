# Moving and removing files

Change file names or remove files without confusing Git’s saved history.

## What is it?

Moving or deleting a file changes your project folder. Git records that change when it is staged and committed. The earlier versions still remain in past commits.

## How it works

git mv page.txt home.txt moves the file on disk and stages the old path’s removal and new path’s addition. Git can recognise a rename by comparing file content; it does not store a special rename event in the commit. Moving the file outside Git and staging both paths has the same effect.

git rm page.txt deletes the working file and stages its removal. git rm --cached page.txt stages the removal from Git but leaves the working file on disk. The latter is useful for files you want to keep locally but ignore in future commits.

![Each row starts with a tracked page.txt in a clean repository. The middle shows what remains on disk and the right shows what the next commit records.](../assets/diagrams/moving-and-removing-files.svg)

*Each row starts with a tracked page.txt in a clean repository. The middle shows what remains on disk and the right shows what the next commit records.*

> [!IMPORTANT]
> Check for uncommitted work before removing files. Git normally refuses unsafe removals; avoid -f unless you understand what will be lost. A staged deletion does not erase older commits.

## Common commands

| Command | What it does |
|---|---|
| `git mv page.txt home.txt` | Rename or move and stage the change. |
| `git rm page.txt` | Delete the working file and stage removal. |
| `git rm --cached page.txt` | Keep the working file; stage removal from tracking. |
| `git status` | Inspect the changes before committing. |

**Related:** [Ignoring files (.gitignore)](gitignore.md) · [Status and differences](status-and-diff.md)

**References:** [git-mv](https://git-scm.com/docs/git-mv) · [git-rm](https://git-scm.com/docs/git-rm) · [git-diff](https://git-scm.com/docs/git-diff)

[Back to index](../README.md)
