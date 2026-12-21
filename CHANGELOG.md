# Changelog

Newest first. Versions and codenames follow [VERSIONING.md](VERSIONING.md); each release names the
HelloGitty release it embeds.

## Unreleased

## v0.2.0 (27) · Black Bombay (baby)

Tag `v0.2.27`. Embeds HelloGitty v0.2.0 (47), tag `v0.2.47`.

### Added

- `VERSIONING.md`, this changelog, and a release workflow that publishes a release page with the
  zip and its sha256 for every version tag. (#4)

### Changed

- Builds are reproducible: two back-to-back builds on one Go toolchain give a byte-identical
  `board.wasm` and zip. (#4)
- `build.sh` stops with a clear message when the HelloGitty source folder is missing, and the
  README documents `HELLOGITTY_ROOT`. (#2, #3)

### Known Issues

- The side panel's look still comes from the dashboard page that HelloGitty's React conversion is
  replacing. (#1)

## Before v0.2.27

Nothing before v0.2.27 is tagged. These builds were made by hand; their zips are not in the
repository.

| Version | Date | Commit | What changed |
|---|---|---|---|
| 0.2.27 | 2026-10-29 | `a792840` | Visual parity with the dashboard: header border, work-sort buttons |
| 0.2.26 | 2026-10-29 | `14f1c76` | Synced with HelloGitty v0.2.26; toolbar removed |
| 0.2.20 | 2026-10-28 | `a19c6b3` | Unread GitHub notifications light up New markers; notifications scope asked for and disclosed |
| 0.2.18 | 2026-10-28 | `83e9e05` | First versioned build: header breakpoint, popup width, alert cells, mascot window |
