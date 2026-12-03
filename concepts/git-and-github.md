# Git and GitHub

Save the history of a project and share it when you need to.

## What is it?

Git is a tool that keeps saved versions of your project. Each saved version is called a commit. You can look back at an earlier commit, compare it with your current work, or continue developing from it. This is version control: keeping a record of how files change over time.

## How it works

Think of a project as one folder with a timeline attached. Instead of creating folders named project-final and project-final-2, you save commits A, B and C in Git. Each represents the complete set of tracked files at that point; Git reuses identical content rather than storing needless copies.

Git works locally, without GitHub or an internet connection. A normal Git clone has its own history (distributed version control). In a centralised system, the central server holds the main history. GitHub is a hosting service for Git repositories, with sharing, reviews and collaboration tools.

![The computer has its own history. GitHub has a separate copy of that history; the two only exchange changes when you communicate with the remote.](../assets/diagrams/git-and-github.svg)

*The computer has its own history. GitHub has a separate copy of that history; the two only exchange changes when you communicate with the remote.*

> [!IMPORTANT]
> Saving a commit does not automatically upload it to GitHub. Git and GitHub are separate things.

## Common commands

| Command | What it does |
|---|---|
| `git --version` | Check whether Git is installed. |
| `git log --oneline` | See saved commits in an existing repository. |

**Related:** [Repositories](repositories.md) · [Commits](commits.md)

**References:** [Getting-Started-What-is-Git%3F](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) · [what-is-github](https://docs.github.com/en/get-started/start-your-journey/what-is-github)

[Back to index](../README.md)
