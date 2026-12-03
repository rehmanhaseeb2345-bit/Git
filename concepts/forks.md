# Forks

Work on your own online copy of someone else’s project.

## What is it?

A fork is a separate GitHub repository connected to another repository. A clone is a copy on your computer. A branch is a movable name inside a repository. You can fork a project, clone your fork, then make a branch for your change.

## How it works

After cloning your fork, origin normally points to your fork. Add a remote named upstream for the original project. To update your fork’s main, fetch upstream, switch to your local main and integrate upstream/main (fast-forward only is a safe starting choice). Push main to origin to update your fork. If the branches have diverged, inspect and integrate deliberately.

For a contribution, create a feature branch from an updated starting point, commit and push to your fork. Open a PR with the original repository as the base and your fork’s feature branch as the source.

![Fetch from the original; push your work to your fork; propose it back to the original through a PR.](../assets/diagrams/forks.svg)

*Fetch from the original; push your work to your fork; propose it back to the original through a PR.*

> [!IMPORTANT]
> origin and upstream are just remote names. Verify their URLs before pushing. The GitHub “Sync fork” option changes the online fork, not the clone on your computer. Do not use a force sync to discard work without inspecting it.

## Common commands

| Command | What it does |
|---|---|
| `git clone <fork-url>` | Clone your fork to your computer. |
| `git remote add upstream <original-url>` | Name the original repository upstream. |
| `git fetch upstream` | Download the original project’s latest commits. |
| `git switch main` | Choose your fork’s local main branch. |
| `git merge --ff-only upstream/main` | Catch up if your local main has not diverged. |
| `git push origin main` | Update your online fork. |
| `git push -u origin feature` | Publish your contribution branch to the fork. |

**Related:** [Remotes](remotes.md) · [Fetch, pull & push](fetch-pull-and-push.md) · [Pull requests](pull-requests.md)

**References:** [About forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks) · [Syncing a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)

[Back to index](../README.md)
