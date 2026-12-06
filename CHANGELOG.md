# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this project uses date-based versions in the form `YYYY.MM.DD` instead of Semantic Versioning.

This file records changes to the tracker itself: its policies, files, corrections, and process. It does not list algorithm entries. For those, see the Entries index in the [README](README.md#entries) and the [`entries/`](entries/) folder.

## [Unreleased]

### Added

- `METHODOLOGY.md`, which explains what the tracker watches, how it reads commits, what counts as ranking-relevant, how claims are pinned to exact lines, how facts, guesses and recommendations are labeled, how review and corrections work, and what the tracker cannot see ([PR 7]).
- A "Current key weights" table in the README, with the `home-mixer` and `vm-ranker` defaults side by side, each value linked to its exact lines at a pinned upstream commit. The same values are in `latest.json` under a new `weights` field; the existing fields are unchanged ([PR 7]).
- `.editorconfig`, `.markdownlint.jsonc` and `.pre-commit-config.yaml`, so Markdown, JSON and YAML can be checked locally, and sections in `CONTRIBUTING.md` on running the checks and on semantic line breaks ([PR 7]).
- `feed.xml`, an Atom feed of every entry, newest first, linked from the README. Each new entry adds an item in the same pull request ([PR 8]).
- A one-sentence `summary` field in entry front matter, used for the feed. It was added to the two existing entries; their text is unchanged ([PR 8]).
- `GLOSSARY.md`, plain-words definitions of the terms used in entries, linked from the README, `METHODOLOGY.md` and `TEMPLATE.md` ([PR 8]).
- Decision records in `docs/decisions/`: keeping GitHub Actions off (and so not using GitHub Pages), a pull request for every change, licensing, tracking both weight copies, and date-based versions ([PR 8]).
- Monthly rollups: `ROLLUP_TEMPLATE.md`, the file name `entries/YYYY-MM-DD-rollup-YYYY-MM.md`, and a section in `METHODOLOGY.md`. The first rollup will cover December 2026 ([PR 8]).
- An XML syntax check in `.pre-commit-config.yaml`, and a pull request checklist item for the feed ([PR 8]).

### Changed

- `CONTRIBUTING.md` no longer says the maintainer reviews every entry before it lands on `main`. Entries are published as pull requests with no separate approval step, and are reviewed afterward. The 2026.12.04 notes below carry the older wording ([PR 7]).
- The pull request checklist has a new item for regenerating the weights table when an upstream weights file changes ([PR 7]).

### Fixed

- The weights-table caveat in the README said upstream did not name `vm-ranker/params.rs` as synced to production values. Upstream has named both files since commit `e19d150d`; the caveat now says so, and the fix is logged in `CORRECTIONS.md`.
- The heading in `TEMPLATE.md` was written as `# <Title>`, which GitHub hid as an HTML tag. It now shows as a literal placeholder ([PR 7]).
- `CODE_OF_CONDUCT.md` had a few doubled blank lines. They are collapsed; the text is unchanged ([PR 7]).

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
[PR 7]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/7
[PR 8]: https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/8
