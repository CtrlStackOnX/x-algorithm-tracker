# Contributing

This is an unofficial, independent project. It is not affiliated with, endorsed by, or sponsored by X Corp. or xAI.

## How entries are written

Entries are drafted by an automated watcher that reads new commits in [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) and posts from [@XOpenSource](https://x.com/XOpenSource).
Each entry is published as its own pull request.
There is no separate approval step before it goes live; the maintainer and readers review published entries afterward, and mistakes are fixed through corrections.
Every entry should follow [TEMPLATE.md](TEMPLATE.md).
[METHODOLOGY.md](METHODOLOGY.md) explains the whole process and its limits, [GLOSSARY.md](GLOSSARY.md) defines the terms, and [docs/decisions/](docs/decisions/README.md) records why the tracker is run this way.

Each entry has a one-sentence `summary` in its front matter.
The pull request that adds an entry also adds an item for it to [`feed.xml`](feed.xml), newest first, using that summary.
A monthly rollup follows [ROLLUP_TEMPLATE.md](ROLLUP_TEMPLATE.md).

## Evidence and labeling

Every claim about the ranking code must link the exact lines at a specific upstream commit (or a compare range), not a moving branch tip. Label facts from the published code separately from guesses and interpretation.
[METHODOLOGY.md](METHODOLOGY.md) says what each label means and how confidence is judged.

The table under "Current key weights" in the README, and the `weights` field in `latest.json`, are regenerated whenever an upstream commit changes either weights file.
Do not edit what is between the `weights-table` markers by hand.
If a value looks wrong, open a factual correction.

## Corrections and pull requests

Corrections are welcome. Open an Issue with the [Factual correction](https://github.com/CtrlStackOnX/x-algorithm-tracker/issues/new?template=factual-correction.yml) form and include a link to the relevant published code. See [CORRECTIONS.md](CORRECTIONS.md) for how fixes are made and logged. Pull requests are squash-merged onto `main`.

## Checks before you push

The repository has a few automated checks: file endings and trailing whitespace, JSON, YAML and XML syntax, and Markdown linting with [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2).
They run through [pre-commit](https://pre-commit.com/).
GitHub Actions is turned off for this repository, so nothing runs for you on GitHub.
Run the checks yourself before you push:

```bash
pip install pre-commit
pre-commit install            # optional: run the checks on every commit
pre-commit run --all-files    # run them on the whole repository now
```

The first run downloads the tools it needs, including Node for the Markdown linter, so it needs network access.
If a check fixes a file, it reports a failure; look at the change and run it again.
The Markdown rules are in `.markdownlint.jsonc`, and editor settings are in `.editorconfig`.
Line length is not checked.
`LICENSE` is left out of the end-of-file fix because it is the verbatim license text.

## Semantic line breaks

In new or edited Markdown text, write one sentence or one clause per line, as described in [Semantic Line Feeds](https://sembr.org/).
Markdown joins the lines of a paragraph, so the page looks the same.
In a pull request, though, a change to one sentence shows up as a change to one line.

- Break after the end of a sentence.
- Break inside a long sentence at a clause boundary, such as after a comma or before "and" or "but".
- Do not wrap at a fixed column, and do not break inside a link or a code span.
- Do not end a line with two spaces to force a break; start a new paragraph or list item instead.

Do not rewrap existing text just to match.
Older entries keep their line breaks, and only the lines you change need to follow this.

## Code of Conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Changelog and releases

[CHANGELOG.md](CHANGELOG.md) follows [Keep a Changelog 2.0.0](https://keepachangelog.com/en/2.0.0/). It records changes to the tracker itself, not algorithm entries. Entries are listed in the Entries index in the [README](README.md#entries).

**When to update it.** Add a line under `Unreleased` in the same pull request when a change affects how the tracker works or what readers and contributors see: policies, templates, repository files, process, or a correction to a published entry. Write one plain sentence for readers, under the type that fits: Added, Changed, Deprecated, Removed, Fixed, or Security. Do not add a line for a new entry, a typo fix, or internal housekeeping, and do not paste commit messages.

**When to cut a release.** Cut one when a batch of notable changes to the tracker is ready, not for each entry. Versions are dates in the form `YYYY.MM.DD`. A second release on the same day adds a suffix, such as `2026.12.04.1`. To release:

1. In a pull request, rename `Unreleased` to the new version and date, add a fresh empty `Unreleased` section above it, and update the links at the bottom of `CHANGELOG.md`.
2. In the same pull request, update `version` and `date-released` in `CITATION.cff`.
3. After it is merged, create a GitHub Release. Use the version as the tag, point it at the merge commit, and copy that version's section from the changelog into the release notes.
