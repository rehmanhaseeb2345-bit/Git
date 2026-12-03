# Fetch, pull & push

Download, bring in or send saved changes.

## What is it?

Fetch downloads commits without changing your current branch or files. Pull fetches and then integrates the downloaded work into your current branch. Push sends commits from your local branch to a branch on the server.

## How it works

An upstream is the branch your local branch is set to follow. git push -u origin feature sets origin/feature as the upstream after a successful or up-to-date push. With the usual matching branch names, later pull and push can use that connection. git status and git branch -vv show ahead/behind counts using the last-known remote position.

If a push is rejected because the server has new work, fetch and inspect it first. Merge it or rebase your own unpublished commits, then push again. Pull can merge, rebase or refuse a non-fast-forward update; choose the mode explicitly.

![Fetch moves the local record; pull also updates your current branch; push advances the server (and normally the local record).](../assets/diagrams/fetch-pull-and-push.svg)

*Fetch moves the local record; pull also updates your current branch; push advances the server (and normally the local record).*

> [!IMPORTANT]
> Start with clean files before pulling. A rejected push is not a reason to force-push. If history has diverged, decide how to integrate it and resolve conflicts before trying again.

## Common commands

| Command | What it does |
|---|---|
| `git fetch origin` | Refresh remote-tracking branches; keep your files unchanged. |
| `git pull --ff-only` | Update only if no new merge or replay is needed. |
| `git pull --no-rebase` | Fetch and integrate using merge. |
| `git pull --rebase` | Fetch and replay your local commits on the incoming work. |
| `git push -u origin feature` | Publish feature and set its upstream. |
| `git branch -vv` | Show local branches and their upstream information. |
| `git log --oneline --left-right HEAD...@{u}` | Inspect commits unique to each side (after fetch). |

**Related:** [Remotes](remotes.md) · [Merging](merging.md) · [Rebasing](rebasing.md) · [Merge conflicts](merge-conflicts.md)

**References:** [git-fetch](https://git-scm.com/docs/git-fetch) · [git-pull](https://git-scm.com/docs/git-pull) · [git-push](https://git-scm.com/docs/git-push)

[Back to index](../README.md)
