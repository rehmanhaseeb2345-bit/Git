# GitHub merge methods

Choose how the approved work appears in the target history.

## What is it?

A pull request can bring the same feature into main in three different ways. The finished files can be the same, but the history you see afterwards will be different.

## How it works

Create a merge commit keeps the original feature commits C and D and adds M, a commit connecting both histories. Squash and merge combines the feature’s changes into one new commit S on main; C and D are not parents of S.

Rebase and merge recreates the feature’s commits individually as C′ and D′ on top of main, with new IDs and no merge commit. GitHub does not move the source branch as part of these operations. Available buttons depend on repository settings, branch rules and whether GitHub can merge the work cleanly.

![Same input, three different target histories. Prime marks denote newly recreated commits; S contains the combined feature changes.](../assets/diagrams/github-merge-methods.svg)

*Same input, three different target histories. Prime marks denote newly recreated commits; S contains the combined feature changes.*

> [!IMPORTANT]
> After squash or rebase merging, the original source commits may not be reachable from main. Do not assume they were merged by ancestry. Check the PR and changes before reusing or deleting the branch.

## Choose a merge method

| Action / command | What it does |
|---|---|
| Create a merge commit | Keep original commits and the connection between branches. |
| Squash and merge | One target commit per PR; convenient for many small edits. |
| Rebase and merge | Keep individual changes as a straight line of new commits. |
| Settings / Pull Requests | Enable permitted methods; follow the team’s policy. |

**Related:** [Merging](merging.md) · [Rebasing](rebasing.md) · [Squashing](squashing.md) · [Pull requests](pull-requests.md)

**References:** [Pull request merges](https://docs.github.com/en/pull-requests/reference/pull-request-merges) · [Merge settings](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)

[Back to index](../README.md)
