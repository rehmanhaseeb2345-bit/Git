# Branch rules & checks

Understand the gates a change must pass before reaching main.

## What is it?

A protected branch or a ruleset tells GitHub which changes it will accept. It can require a PR instead of a direct push, approving reviews, successful checks, resolved conversations or a particular history shape.

## How it works

Imagine main as the shared version of a project. Rather than letting every push move it, the server checks the proposed change against the rules. A review is a human decision; a status check is a reported result from automation, such as a test suite. Either can be required independently.

Rulesets can apply to several branches or tags and multiple applicable rules can combine. Classic branch protection targets branch patterns. Admins or approved bypass actors may be exempt depending on configuration. Available protections depend on visibility, account plan, organisation policies and permissions.

![A proposal reaches main only when the applicable requirements and permissions allow it; otherwise GitHub blocks the update.](../assets/diagrams/branch-protection.svg)

*A proposal reaches main only when the applicable requirements and permissions allow it; otherwise GitHub blocks the update.*

> [!IMPORTANT]
> A local commit can succeed even when a later push is blocked by GitHub. Read the server or PR message, satisfy the missing requirement, and avoid disabling protections just to make a push work.

## Where to look / what to do

| Action / command | What it does |
|---|---|
| Settings → Rules → Rulesets | Inspect or configure branch/tag rulesets if authorised. |
| Settings → Branches | Inspect classic branch protection. |
| PR → Review status | Request required reviews; address requested changes. |
| PR → Checks | Read the failing check and fix the underlying change. |
| Blocked push | Check branch rules, access and remote history. |

**Related:** [GitHub repositories](github-repositories.md) · [Pull requests](pull-requests.md) · [GitHub merge methods](github-merge-methods.md)

**References:** [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)

[Back to index](../README.md)
