# Blame & shortlog

Find the history behind a line of code, or see who contributed.

## What is it?

Git blame attaches a commit, author and date to each line of a file. It helps you find the last change to that line and open the commit to understand why it was changed. Git shortlog groups commits by author.

## How it works

Imagine reading app.py and wondering why the timeout is 30 seconds. Blame connects that line to the commit that last changed it. Open that commit with git show to see the surrounding changes and the author’s message. -L limits the output to the lines you care about.

Shortlog answers a different question: who authored the commits in the selected history? With -s and -n it shows counts, highest first. The counts are not a measure of code quality or effort.

![Blame links individual lines to their last-changing commits; shortlog groups commits, not lines.](../assets/diagrams/blame-and-shortlog.svg)

*Blame links individual lines to their last-changing commits; shortlog groups commits, not lines.*

> [!IMPORTANT]
> A blame result is a starting point, not proof of who caused a bug. Formatting, moves and later edits can change attribution. Use -w to ignore whitespace changes and inspect the full commit before drawing conclusions.

## Common commands

| Command | What it does |
|---|---|
| `git blame app.py` | Show line-by-line history. |
| `git blame -L 2,4 app.py` | Show only lines 2 through 4. |
| `git blame -w app.py` | Ignore whitespace differences. |
| `git blame <commit> -- app.py` | Inspect attribution in an earlier version. |
| `git show <commit>` | Read the commit behind a line. |
| `git shortlog -sn HEAD` | Count commits by author in current history. |
| `git shortlog -sne --all` | Count across all refs; include email addresses. |

**Related:** [Searching history](searching-history.md) · [Commits](commits.md) · [Bisect](bisect.md)

**References:** [git-blame](https://git-scm.com/docs/git-blame) · [git-shortlog](https://git-scm.com/docs/git-shortlog) · [git-show](https://git-scm.com/docs/git-show)

[Back to index](../README.md)
