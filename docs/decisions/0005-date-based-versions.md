# 5. Use date-based release versions instead of Semantic Versioning

Date: 2026-12-04

## Status

Accepted

## Context

The tracker keeps a [changelog](../../CHANGELOG.md) of changes to the tracker itself, in the [Keep a Changelog 2.0.0](https://keepachangelog.com/en/2.0.0/) format, and cuts GitHub releases from it.
Semantic Versioning numbers say whether a release breaks a software interface.
The tracker is documentation and has no such interface, so a major, minor or patch number would carry no meaning for readers.
What readers need to know is when a set of changes landed.

## Decision

Releases are versioned by date, in the form `YYYY.MM.DD`.
A second release on the same day adds a suffix, such as `2026.12.04.1`.
The first release, `2026.12.04`, was cut on 2026-12-04 after [#6](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/6).
The release steps are in [CONTRIBUTING.md](../../CONTRIBUTING.md#changelog-and-releases).

## Consequences

- A version tells readers when a release was made, at a glance.
- `CITATION.cff` carries the same version and release date, so citations point to a dated release.
- A version number no longer signals whether anything is incompatible.
  Changes that affect readers or scripts, such as a new field in `latest.json`, are described in the changelog instead.
- Releases are cut for batches of tracker changes, not for each entry.
