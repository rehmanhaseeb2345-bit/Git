# Repositories

Know where the project files end and Git history begins.

## What is it?

A repository (repo) is a project whose versions Git manages. A normal local repository has two parts: the files you edit in the working folder, and a hidden .git directory containing Git’s saved history, staging information and branch references.

## How it works

Run git init inside a project folder to start an empty repository. The existing files remain where they are; Git does not save them until you stage and commit them. Run git clone to copy an existing repository, normally including its history, and check out its files. A remote repository is one you can connect to elsewhere, such as on GitHub. A bare repository stores Git data without a checked-out working folder, so it is useful for sharing rather than editing files directly.

![A normal repository has editable files alongside the hidden Git data. A bare repository has no ordinary working files.](../assets/diagrams/repositories.svg)

*A normal repository has editable files alongside the hidden Git data. A bare repository has no ordinary working files.*

> [!IMPORTANT]
> Never delete .git casually. In a normal repository it removes local history and Git settings; the working files remain, but unshared commits may be lost.

## Common commands

| Command | What it does |
|---|---|
| `git init` | Start a new repository in the current folder. |
| `git clone <url>` | Copy an existing repository into a new folder. |
| `git rev-parse --show-toplevel` | Find the root of the working folder. |
| `git clone --bare <url>` | Create a copy without checked-out project files. |

**Related:** [Git and GitHub](git-and-github.md) · [Working files and staging](working-directory-and-staging.md)

**References:** [git-init](https://git-scm.com/docs/git-init) · [git-clone](https://git-scm.com/docs/git-clone) · [gitrepository-layout](https://git-scm.com/docs/gitrepository-layout)

[Back to index](../README.md)
