# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this project uses date-based versions in the form `YYYY.MM.DD` instead of Semantic Versioning.

This file records changes to the tracker itself: its policies, files, corrections, and process. It does not list algorithm entries. For those, see the Entries index in the [README](README.md#entries) and the [`entries/`](entries/) folder.

## [Unreleased]

## [2026.12.04] - 2026-12-04

First release. The repository launched on 2026-12-03 with a baseline entry and published its first change entry on 2026-12-04. This release covers the launch files and the policies, community files, and review process added around them. Two internal test pull requests ([PR 1], [PR 2]) that added and then removed a temporary file are not listed.

### Added

- README with an Entries index, `TEMPLATE.md` for entries, and `latest.json` for cheap change detection (launch, 2026-12-03).
- `SECURITY.md`, with private vulnerability reporting turned on ([PR 3]).
- `CONTRIBUTING.md`: entries are drafted by an automated watcher and reviewed by the maintainer, every claim links exact lines at a pinned commit, and facts are labeled separately from guesses ([PR 3]).
- `LICENSE`: CC BY 4.0 for the writeups. Quoted code excerpts remain under the upstream Apache License 2.0 ([PR 3]).
- `CORRECTIONS.md`, which explains how errors are reported and fixed and keeps a log of corrections, and an optional `Updated YYYY-MM-DD` note in `TEMPLATE.md` ([PR 4]).
- A visible disclaimer at the top of the README ([PR 4]).
- A pull request checklist and `CODEOWNERS` ([PR 4]).
- A social preview image file, 1280 by 640 pixels, at `.github/social-preview.png` ([PR 4], [PR 5]).
- Issue forms for factual corrections and explainer requests, with `correction` and `explainer` labels, blank issues turned off, and links to private security reporting, the README, and the corrections policy ([PR 6]).
- `CODE_OF_CONDUCT.md`, adapted from the Contributor Covenant 3.0 ([PR 6]).
- `CITATION.cff`, so GitHub shows a "Cite this repository" option ([PR 6]).
- This changelog, a guide to updating it and cutting releases in `CONTRIBUTING.md`, and an SPDX license identifier in the README ([PR 6]).
- Secret scanning with push protection, and Dependabot alerts and security updates (repository settings).

### Changed

- `main` is protected: changes go through a pull request, history stays linear, squash merging is the only merge method, and commits on `main` are signed. Repository admins can bypass these rules, so a single maintainer can still merge. The first entries were pushed directly before this rule was in place.

### Fixed

- The 2026-12-04 entry quoted the `vm-ranker` copy of the weights as the published defaults and called reply the largest weight. It now says which copy it quotes, names the `home-mixer` values, and notes that share-via-copy-link (20.0) is the largest weight. This is logged in `CORRECTIONS.md` ([PR 4]).

[Unreleased]: https://github.com/CtrlStackOnX/x-algorithm-tracker/compare/2026.12.04...HEAD
[2026.12.04]: https://github.com/CtrlStackOnX/x-algorithm-tracker/releases/tag/2026.12.04
[PR 1]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/1
[PR 2]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/2
[PR 3]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/3
[PR 4]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/4
[PR 5]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/5
[PR 6]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/6
