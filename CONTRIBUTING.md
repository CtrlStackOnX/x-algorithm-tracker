# Contributing

This is an unofficial, independent project. It is not affiliated with, endorsed by, or sponsored by X Corp. or xAI.

## How entries are written

Entries are drafted by an automated watcher that reads new commits in [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) and posts from [@XOpenSource](https://x.com/XOpenSource). The maintainer reviews them before they land on `main`. Every entry should follow [TEMPLATE.md](TEMPLATE.md).

## Evidence and labeling

Every claim about the ranking code must link the exact lines at a specific upstream commit (or a compare range), not a moving branch tip. Label facts from the published code separately from guesses and interpretation.

## Corrections and pull requests

Corrections are welcome. Open an Issue with the [Factual correction](https://github.com/CtrlStackOnX/x-algorithm-tracker/issues/new?template=factual-correction.yml) form and include a link to the relevant published code. See [CORRECTIONS.md](CORRECTIONS.md) for how fixes are made and logged. Pull requests are squash-merged onto `main`.

## Code of Conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Changelog and releases

[CHANGELOG.md](CHANGELOG.md) follows [Keep a Changelog 2.0.0](https://keepachangelog.com/en/2.0.0/). It records changes to the tracker itself, not algorithm entries. Entries are listed in the Entries index in the [README](README.md#entries).

**When to update it.** Add a line under `Unreleased` in the same pull request when a change affects how the tracker works or what readers and contributors see: policies, templates, repository files, process, or a correction to a published entry. Write one plain sentence for readers, under the type that fits: Added, Changed, Deprecated, Removed, Fixed, or Security. Do not add a line for a new entry, a typo fix, or internal housekeeping, and do not paste commit messages.

**When to cut a release.** Cut one when a batch of notable changes to the tracker is ready, not for each entry. Versions are dates in the form `YYYY.MM.DD`. A second release on the same day adds a suffix, such as `2026.12.04.1`. To release:

1. In a pull request, rename `Unreleased` to the new version and date, add a fresh empty `Unreleased` section above it, and update the links at the bottom of `CHANGELOG.md`.
2. In the same pull request, update `version` and `date-released` in `CITATION.cff`.
3. After it is merged, create a GitHub Release. Use the version as the tag, point it at the merge commit, and copy that version's section from the changelog into the release notes.
