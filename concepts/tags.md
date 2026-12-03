# Tags

Give an important saved version a name that stays in place.

## What is it?

A tag is a name for a particular saved version, usually a commit. A branch label normally moves forward as you commit; a tag stays on the same version unless you deliberately replace or delete it.

## How it works

Use a lightweight tag for a simple local label. An annotated tag also stores a tagger, date and message, making it more useful for releases. In the diagram, v1.0 stays on B while main moves to D.

A tag created on your computer is not automatically published by a normal push. Push that tag explicitly when you want to share it. A GitHub release can be built from a tag and include release notes and downloadable assets.

![The branch advances from C to D. Both kinds of tag stay attached to B; the annotated tag also carries metadata.](../assets/diagrams/tags.svg)

*The branch advances from C to D. Both kinds of tag stay attached to B; the annotated tag also carries metadata.*

> [!IMPORTANT]
> Treat published version tags as permanent. Do not move or delete them casually: other people may already depend on that version. A local tag deletion does not remove its remote counterpart.

## Common commands

| Command | What it does |
|---|---|
| `git tag` | List local tags. |
| `git tag demo` | Create a lightweight tag at HEAD. |
| `git tag -a v1.0 -m "Release 1.0"` | Create an annotated tag at HEAD. |
| `git tag -a v1.0 <commit> -m "Release 1.0"` | Tag an earlier commit instead (alternative). |
| `git show v1.0` | Inspect the tagged version. |
| `git push origin v1.0` | Publish just this tag. |
| `git tag -d demo` | Delete the local demo tag. |
| `git push origin --delete v1.0` | Delete a remote tag only when coordinated. |

**Related:** [Commits](commits.md) · [Branches](branches.md) · [Issues & releases](issues-and-releases.md)

**References:** [git-tag](https://git-scm.com/docs/git-tag) · [git-push](https://git-scm.com/docs/git-push)

[Back to index](../README.md)
