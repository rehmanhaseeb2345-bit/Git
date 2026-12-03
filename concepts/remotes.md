# Remotes

Know which copy of the project you are looking at.

## What is it?

A remote is a named connection to another Git repository. The name origin usually means the repository you cloned from. It is a nickname for a URL, not a special Git command or the name of your online branch.

## How it works

Picture three locations: main on your computer, origin/main on your computer, and main on GitHub. Your local main is where you save your own commits. origin/main is Git’s last-known position of the online branch (a remote-tracking branch). GitHub has the actual online branch.

Fetch refreshes that local record. Pull also brings the downloaded work into your current branch; push sends committed work to the server. A successful push can also refresh origin/main. None of these operations automatically uploads your unsaved edits.

![Your local branch, the locally stored remote position and the live server branch are three different things.](../assets/diagrams/remotes.png)

*Your local branch, the locally stored remote position and the live server branch are three different things.*

> [!IMPORTANT]
> origin/main may be out of date. Fetch before using it to compare your work with the server. Adding a remote alone does not download or upload anything.

## Common commands

| Command | What it does |
|---|---|
| `git remote -v` | Show remote names and their fetch/push URLs. |
| `git remote add origin <url>` | Connect a local repository to a remote URL. |
| `git remote set-url origin <url>` | Change the URL of an existing remote. |
| `git branch -r` | List locally stored remote-tracking branches. |

**Related:** [Repositories](repositories.md) · [Branches](branches.md) · [Fetch, pull & push](fetch-pull-and-push.md)

**References:** [git-remote](https://git-scm.com/docs/git-remote) · [Remote branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)

[Back to index](../README.md)
