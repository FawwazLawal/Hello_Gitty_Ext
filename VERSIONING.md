# Versioning

HelloGitty for Chrome follows [HelloGitty's versioning](https://github.com/FawwazLawal/hellogitty/blob/main/VERSIONING.md),
because it embeds a HelloGitty build: the "Your work" classifier is compiled from HelloGitty's own source.

**Only the owner declares a new version, graduates a codename, or starts a new one.** Nobody drops
"(baby)", bumps a minor or major version, or invents a name on their own initiative. The patch
number moves on its own, one per publish.

## Tags, the manifest and the number in brackets

- **The tag** is plain semantic versioning, `vMAJOR.MINOR.PATCH`, on the merge commit on `main`.
- **The manifest version** equals the tag without the `v` (`v0.2.27` → `"version": "0.2.27"`).
  Chrome allows one to four integers there, so no prerelease suffix ever appears in it.
- **The displayed form** puts the patch count in brackets after the version it counts from:

```
tag        manifest   shown as
v0.2.27    0.2.27     v0.2.0 (27)
v0.2.28    0.2.28     v0.2.0 (28)
v0.3.0     0.3.0      v0.3.0          the owner declared 0.3.0; the count starts again
```

## Codename

The codename is **HelloGitty's** (today Black Bombay), with "(baby)" while that codename has not
grown up. "(baby)" is a human label in release titles and the changelog, never part of a tag or
the manifest. Each changelog section and release page names the HelloGitty release it embeds.

## The weekly cut

`main` is published as a release **every Sunday at 11:59 PM MST** when `dev` is ahead of `main`.
A week in which `dev` did not move cuts nothing. A release that skips a step (a page made by hand,
a workflow that did not run) says so on its page.

**Publishing a release:**
1. Set `manifest.json`'s `version` to the new number.
2. Rename `## Unreleased` in CHANGELOG.md to the new release, naming the HelloGitty release embedded.
3. Merge `dev` into `main` with a merge commit, then tag that merge commit with an annotated tag
   whose message is the release title: "v0.2.0 (27) - Black Bombay (baby)".
4. Push the commit and the tag.

The release workflow (`.github/workflows/release.yml`) runs the reproducible build, attaches the
zip with its sha256 in `checksums.txt`, and creates the page with that title and the changelog
section as its notes.

A version number is never reused or removed.
