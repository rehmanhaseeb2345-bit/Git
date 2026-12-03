# Squashing

Combine several small changes into one meaningful commit.

## What is it?

A feature may contain three commits: build the page, fix a typo and adjust the layout. Squashing combines their changes into one saved version, rather than keeping every small step in the new history.

## How it works

With git merge --squash feature on main, Git prepares the combined changes in the working files and staging area. You then commit them as S. Feature keeps its original commits C, D and E. S has only one parent; Git does not record feature as merged through a second parent.

Interactive rebase is different: on your own feature branch, git rebase -i HEAD~3 lets you keep the first commit and mark the following two squash (or fixup). This rebuilds those commits on feature itself.

![Squash merge creates S on main. Feature still points to E, and no merge link connects S to E.](../assets/diagrams/squashing.svg)

*Squash merge creates S on main. Feature still points to E, and no merge link connects S to E.*

> [!IMPORTANT]
> Do not squash shared history using interactive rebase without coordinating. After a squash merge, git branch --merged may not list feature: its changes are included, but its original commits are not ancestors of main. Check before deleting.

## Common commands

| Command | What it does |
|---|---|
| `git switch main` | Choose where the combined change will go. |
| `git merge --squash feature` | Prepare the combined changes without a merge commit. |
| `git status` | Check the staged result and conflicts. |
| `git commit -m "Add feature"` | Save the combined changes as one commit. |
| `git rebase -i HEAD~3` | Combine or edit three recent local commits (with a parent). |

**Related:** [Merging](merging.md) · [Rebasing](rebasing.md) · [Branches](branches.md)

**References:** [git-merge](https://git-scm.com/docs/git-merge) · [git-rebase](https://git-scm.com/docs/git-rebase)

[Back to index](../README.md)
