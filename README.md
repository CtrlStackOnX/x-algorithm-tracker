# x-algorithm-tracker

Unofficial tracker of X's open-source For You algorithm: what changed and what it means for growing an account.

X publishes the code behind its For You feed at
[xai-org/x-algorithm](https://github.com/xai-org/x-algorithm). Thank you to the X team for
opening it up. This repo reads the changes and explains the ones that affect ranking, in plain
words, for small creators and developers.

> **Disclaimer.** This is an unofficial, independent project. It is not affiliated with or endorsed by X Corp. or xAI. It is based on published open-source defaults, which may differ from what runs live. Nothing here is advice.

## How it works

- It watches two sources:
  1. The upstream repo [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm). Upstream
     gets near-daily commits that are all titled "Open-source X Recommendation Algorithm", so the
     commit message says nothing. Each new commit is diffed and read.
  2. Official announcements from [@XOpenSource](https://x.com/XOpenSource).
- **An entry is written only when something ranking-relevant changes**: weights, signals, filters,
  penalties, candidate sources, reply or link handling, visibility rules. Cleanup commits,
  refactors, tests and build files are skipped.
- Every entry shows its evidence: commit or compare links, file paths, and the exact changed lines,
  or the post link. My interpretation is always labeled as interpretation.
- Every entry ends with what to do differently and a confidence level.

## Repo layout

```
README.md          this file, with the Entries index
TEMPLATE.md        the template every entry follows
CONTRIBUTING.md    how entries are written and how to send a correction
CORRECTIONS.md     how errors are reported and the corrections log
SECURITY.md        how to report a problem
LICENSE            CC BY 4.0 for writeups in this repo
latest.json        {"updated", "latest_entry", "upstream_sha"} for cheap change detection
entries/           one markdown file per entry
```

Entry file names: `entries/YYYY-MM-DD-<source>-<short-slug>.md`, where `<source>` is `repo` or
`xopensource`. Each entry starts with YAML front matter (`title`, `date`, `source`, `source_links`,
`upstream_ref`, `compared_to`, `confidence`) and then these sections in order: What changed, Why it
matters for ranking (interpretation), What to do differently, Confidence.

## How to follow

- Watch this repo on GitHub (Watch, then Custom, then Pushes), or subscribe to the commit feed:
  <https://github.com/CtrlStackOnX/x-algorithm-tracker/commits/main.atom>
- To check cheaply from a script, fetch `latest.json` and compare `latest_entry` or
  `upstream_sha` with what you saw last time:
  <https://raw.githubusercontent.com/CtrlStackOnX/x-algorithm-tracker/main/latest.json>
- To see raw upstream activity yourself:
  <https://github.com/xai-org/x-algorithm/commits/main.atom>
- Questions or corrections: open an issue.

## Entries

Newest first.

| Date | Source | Title | Link |
| --- | --- | --- | --- |
| 2026-12-04 | repo | Posts labeled as reply, share or click bait now lose those predicted signals in ranking | [entries/2026-12-04-repo-engagement-bait-heads-excluded.md](entries/2026-12-04-repo-engagement-bait-heads-excluded.md) |
| 2026-12-03 | repo | Baseline: how For You ranking works as of commit f8902ae4 | [entries/2026-12-03-repo-baseline.md](entries/2026-12-03-repo-baseline.md) |

## Disclaimer

This is an unofficial, independent project. It is not affiliated with, endorsed by, or sponsored by
X Corp. or xAI. It describes the public code as published. The public repository may lag or lead
what runs in production, and values can differ between experiments and the published defaults, so
treat everything here as a reading of the published code, not a guarantee of how the live feed
behaves. Code excerpts are short quotes from the Apache-2.0 licensed upstream repository, with
links to the source.

## License

Writeups in this repository are licensed under [CC BY 4.0](LICENSE). Quoted code excerpts remain under the Apache License 2.0 of the upstream [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) repository.
