# Bisect

Find the first bad commit without testing every saved version.

## What is it?

Git bisect helps you find the commit that introduced a bug. You tell Git one version that works (good) and one that fails (bad). Git checks out a commit between them for you to test.

## How it works

On a straight history, each answer removes about half the remaining candidates. If the tested version is good, search the newer half. If it is bad, search the older half, including that commit. Repeat until Git identifies the first bad commit. It also works on branch histories, where Git chooses candidates using the commit graph.

Start with clean files. Use the same reliable test at every step. In the example, A works and H fails; D works, F fails, and E works, so F is the first bad version. Inspect F, then reset bisect to return to where you began.

![Each test narrows the range. After E passes and F fails, F is the first bad commit in this example.](../assets/diagrams/bisect.svg)

*Each test narrows the range. After E passes and F fails, F is the first bad commit in this example.*

> [!IMPORTANT]
> Bisect changes the checked-out version. Save your work first. If a commit cannot be tested, use skip; Git may report several possible bad commits if it cannot distinguish them. Do not mark an untestable version good or bad.

## Common commands

| Command | What it does |
|---|---|
| `git bisect start` | Begin the investigation. |
| `git bisect bad <bad-commit>` | Mark a known failing version. |
| `git bisect good <good-commit>` | Mark a known working version; Git picks a candidate. |
| `git bisect good / git bisect bad` | After testing, report the result (choose one). |
| `git bisect skip` | Skip a version you cannot test. |
| `git bisect run ./test.sh` | Automate a reliable test: 0 good, 1 bad, 125 skip. |
| `git bisect reset` | End the investigation and return to the starting checkout. |

**Related:** [Searching history](searching-history.md) · [Blame & shortlog](blame-and-shortlog.md) · [HEAD](head.md)

**References:** [git-bisect](https://git-scm.com/docs/git-bisect)

[Back to index](../README.md)
