# Searching history

Find the exact saved change instead of reading every commit.

## What is it?

Git log shows the saved versions of your project. By default, it follows the history leading to your current commit. You can narrow that history by author, date, file, commit message or changed code.

## How it works

Think of each commit as a card containing a message and changes. --grep searches the message on the card. -S finds commits where the number of occurrences of a string changed. -G finds commits with added or removed lines matching a pattern. Use -p or git show to inspect what actually changed.

A..B means commits reachable from B but not A. For example, main..feature shows commits on feature that main does not contain. Add --all to search histories reachable from all refs. Use -- followed by a file path to narrow the search to that file.

![The message search finds B; the code search finds A and C, where timeout was added or removed.](../assets/diagrams/searching-history.svg)

*The message search finds B; the code search finds A and C, where timeout was added or removed.*

> [!IMPORTANT]
> Commit messages and code are different searches. -S can miss edits that leave the number of matches unchanged; -G can find those matching changed lines.

## Common commands

| Command | What it does |
|---|---|
| `git log --oneline --graph --all` | Compact history with branch paths. |
| `git log --stat / git log -p` | File-change summary / full changes (run separately). |
| `git log --author="Sam"` | Find commits by matching author. |
| `git log --since="2026-01-01"` | Commits after the date; --until sets an end. |
| `git log --grep="timeout"` | Search commit messages. |
| `git log -S "timeout"` | Find changes in the string’s occurrence count. |
| `git log -G "timeout"` | Find matching added or removed lines. |
| `git log main..feature -- app.py` | Changes on feature not in main, limited to app.py. |
| `git show <commit>` | Read one commit and its changes. |

**Related:** [Commits](commits.md) · [Status and differences](status-and-diff.md) · [Branches](branches.md)

**References:** [git-log](https://git-scm.com/docs/git-log) · [git-show](https://git-scm.com/docs/git-show) · [git-revisions](https://git-scm.com/docs/git-revisions)

[Back to index](../README.md)
