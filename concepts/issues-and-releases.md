# Issues & releases

Track work, then mark and publish a version of the project.

## What is it?

An issue records a task, bug or discussion about the project. It is not a saved version of the code. A release presents a specific tagged version of the project, with notes and optional downloadable files.

## How it works

Use labels to group issues (for example bug or documentation) and milestones to group work toward a goal or version. A PR can refer to an issue using #12. A supported closing keyword such as Closes #12 in a PR description can close the issue when the PR merges into the default branch.

A Git tag is a name attached to a particular point in history, such as v1.0.0. A GitHub release uses a tag and adds a release page, notes and optional assets such as a compiled application. A tag does not automatically publish a release; a release does not replace the Git history.

![Track the work in an issue, review the change in a PR, mark the saved version with a tag, then publish a release if needed.](../assets/diagrams/issues-and-releases.svg)

*Track the work in an issue, review the change in a PR, mark the saved version with a tag, then publish a release if needed.*

> [!IMPORTANT]
> Tag the intended commit, not just whatever happens to be checked out. Avoid moving a published version tag, and check that release assets contain no credentials or unintended private files.

## Common actions / commands

| Action / command | What it does |
|---|---|
| Issues → New issue | Record a bug, task or improvement. |
| Labels / Milestones | Group work by type or target. |
| Closes #12 | Link and close an issue when the PR reaches the default branch. |
| `git tag -a v1.0.0 -m "Version 1.0"` | Create an annotated tag on the current commit. |
| `git push origin v1.0.0` | Publish that specific tag. |
| Releases → Draft a new release | Choose a tag, add notes/assets and publish when ready. |

**Related:** [Pull requests](pull-requests.md) · [GitHub repositories](github-repositories.md) · [Commits](commits.md)

**References:** [Linking a PR to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue) · [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) · [git-tag](https://git-scm.com/docs/git-tag)

[Back to index](../README.md)
