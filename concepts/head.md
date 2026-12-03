# HEAD

Find the commit you are currently working from.

## What is it?

HEAD is Git’s way of knowing where you are in the project history. Usually it points to the name of your current branch, such as main. That branch points to a commit. When you commit, Git moves the branch name forward and HEAD follows it.

## How it works

If you switch directly to an earlier commit, HEAD points straight to that commit instead of a branch. This is called detached HEAD. It is useful for looking at an old version without moving main. New commits made there do not move main either. If you want to keep them, create a branch before switching away.

HEAD~1 means one commit back along the first-parent path; HEAD~2 means two. HEAD^ also means the first parent; on a merge, HEAD^2 selects the second parent. In a straight history, HEAD~1 and HEAD^ are the same.

![In both panels main points at C. Only HEAD changes: on the left it follows main, on the right it points directly to B.](../assets/diagrams/head.svg)

*In both panels main points at C. Only HEAD changes: on the left it follows main, on the right it points directly to B.*

> [!IMPORTANT]
> Commit or stash edits before switching. If you make commits with detached HEAD, attach a branch before leaving them behind.

## Common commands

| Command | What it does |
|---|---|
| `git status` | Show your current branch or detached state. |
| `git show HEAD~1` | Inspect the previous first-parent commit. |
| `git switch --detach HEAD~1` | Inspect an earlier commit directly (start with clean files). |
| `git switch main` | Return to the main branch. |
| `git switch -c keep-work` | Create a branch here to keep detached commits. |

**Related:** [Commits](commits.md) · [Working files and staging](working-directory-and-staging.md)

**References:** [git-revisions](https://git-scm.com/docs/git-revisions) · [git-switch](https://git-scm.com/docs/git-switch)

[Back to index](../README.md)
