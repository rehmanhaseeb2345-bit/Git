# Pull requests

Ask for a branch’s changes to be reviewed and included.

## What is it?

A pull request (PR) is a proposal on GitHub, not a Git command. It compares a source branch (compare or head) with the branch that should receive the changes (base). For example, compare feature into base main.

## How it works

After pushing feature, open a PR with the correct base and compare branches. Use a draft while the work is unfinished; mark it ready when you want a review. Reviewers can comment, approve or request changes. Checks may run automatically to test the proposed work.

Push more commits to the same source branch to update the open PR. Once requirements are met and someone with permission merges it, the base branch receives the changes. Closing without merging does not add the proposed changes to the base.

![A PR is the review and decision stage between a published feature branch and the target branch.](../assets/diagrams/pull-requests.svg)

*A PR is the review and decision stage between a published feature branch and the target branch.*

> [!IMPORTANT]
> Opening or approving a PR does not merge it. Verify the base and compare branches and the Files changed tab before merging. A green check is not a substitute for reading the change.

## Common actions

| Action / command | What it does |
|---|---|
| `git push -u origin feature` | Publish the source branch. |
| New pull request | Choose the receiving base and source compare branch. |
| Draft / Ready for review | Signal whether the proposal is ready for review. |
| Files changed / Review | Inspect changes; comment, approve or request changes. |
| Checks | Inspect automated results. |
| Merge / Close | Integrate the proposal or close it without integrating. |

**Related:** [Branches](branches.md) · [GitHub merge methods](github-merge-methods.md) · [Branch rules & checks](branch-protection.md)

**References:** [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) · [Merging a PR](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request)

[Back to index](../README.md)
