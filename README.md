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
- [METHODOLOGY.md](METHODOLOGY.md) explains all of this in more detail: how commits are read, what counts as ranking-relevant, how claims are pinned to exact lines, and what the tracker cannot see.
- New to terms like *heads*, *in-network* or *feature switch*? See the [GLOSSARY.md](GLOSSARY.md).
- At the start of each month, a rollup entry sums up the previous month.

## Repo layout

```text
README.md                this file, with the Entries index and the current key weights
TEMPLATE.md              the template every entry follows
ROLLUP_TEMPLATE.md       the template for monthly rollup entries
METHODOLOGY.md           how the tracker works, and its known limits
GLOSSARY.md              plain-words definitions of the terms used here
CHANGELOG.md             changes to the tracker itself (not entries)
CONTRIBUTING.md          how entries are written, local checks, and how to send a correction
CORRECTIONS.md           how errors are reported and the corrections log
CODE_OF_CONDUCT.md       community standards (Contributor Covenant 3.0)
SECURITY.md              how to report a problem
CITATION.cff             how to cite this repository
LICENSE                  CC BY 4.0 for writeups in this repo
latest.json              {"updated", "latest_entry", "upstream_sha"} for change detection,
                         plus "weights" (the current key weights, for scripts)
feed.xml                 Atom feed of every entry, newest first
entries/                 one markdown file per entry
docs/decisions/          decision records: why the tracker is run the way it is
.github/                 issue forms, pull request template, CODEOWNERS, social preview
.editorconfig            editor settings
.markdownlint.jsonc      Markdown lint rules
.pre-commit-config.yaml  local checks (see CONTRIBUTING.md)
```

Entry file names: `entries/YYYY-MM-DD-<source>-<short-slug>.md`, where `<source>` is `repo`,
`xopensource` or `rollup`. Each entry starts with YAML front matter (`title`, `summary`, `date`, `source`, `source_links`,
`upstream_ref`, `compared_to`, `confidence`) and then these sections in order: What changed, Why it
matters for ranking (interpretation), What to do differently, Confidence.
Monthly rollups are named `entries/YYYY-MM-DD-rollup-YYYY-MM.md` and follow [ROLLUP_TEMPLATE.md](ROLLUP_TEMPLATE.md).

## How to follow

- Subscribe to the Atom feed of entries in any feed reader:
  <https://raw.githubusercontent.com/CtrlStackOnX/x-algorithm-tracker/main/feed.xml>
- Watch this repo on GitHub (Watch, then Custom, then Pushes), or subscribe to the commit feed:
  <https://github.com/CtrlStackOnX/x-algorithm-tracker/commits/main.atom>
- To check cheaply from a script, fetch `latest.json` and compare `latest_entry` or
  `upstream_sha` with what you saw last time.
  The `weights` field has the current key weights in the same file:
  <https://raw.githubusercontent.com/CtrlStackOnX/x-algorithm-tracker/main/latest.json>
- To see raw upstream activity yourself:
  <https://github.com/xai-org/x-algorithm/commits/main.atom>
- Questions or corrections: [open an issue](https://github.com/CtrlStackOnX/x-algorithm-tracker/issues/new/choose). See [CORRECTIONS.md](CORRECTIONS.md) for how corrections are handled.
- To see what changed in the tracker itself (policies, files, process), read [CHANGELOG.md](CHANGELOG.md). New algorithm entries are listed under Entries below.
- Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md). To help, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Entries

Newest first.

| Date | Source | Title | Link |
| --- | --- | --- | --- |
| 2026-12-04 | repo | Posts labeled as reply, share or click bait now lose those predicted signals in ranking | [entries/2026-12-04-repo-engagement-bait-heads-excluded.md](entries/2026-12-04-repo-engagement-bait-heads-excluded.md) |
| 2026-12-04 | repo | Dec 2-3 release catch-up: replying back is exempt from reply-spam labels, and the engagement-bait path was wired up a day before it was switched on | [entries/2026-12-04-repo-dec-2-3-release-catch-up.md](entries/2026-12-04-repo-dec-2-3-release-catch-up.md) |
| 2026-12-03 | repo | Baseline: how For You ranking works as of commit f8902ae4 | [entries/2026-12-03-repo-baseline.md](entries/2026-12-03-repo-baseline.md) |

## Current key weights

<!-- weights-table:start -->
**As of upstream commit [`e7afa63d`](https://github.com/xai-org/x-algorithm/commit/e7afa63da5c74739873b29ba8eda293a731f5d78) on 2026-12-04.**
Every value was read from the code at that commit, and links to its exact lines.
A dash means the parameter is not defined in that file.
Sorted by the home-mixer value, highest first.

| Signal | home-mixer | vm-ranker |
| --- | ---: | ---: |
| Share via copy link (`ShareViaCopyLinkWeight`) | [20.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L532-L537) | [20.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L34-L39) |
| Reply (`ReplyWeight`) | [5.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L490) | [5.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L4) |
| Share via DM (`ShareViaDmWeight`) | [5.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L526-L531) | [5.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L28-L33) |
| Quote (`QuoteWeight`) | [5.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L539) | [5.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L41) |
| Follow author (`FollowAuthorWeight`) | [4.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L552-L557) | [4.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L84-L89) |
| Share (`ShareWeight`) | [2.118](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L525) | [2.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L27) |
| Repost (`RetweetWeight`) | [1.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L503) | [1.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L5) |
| Like (`FavoriteWeight`) | [0.708](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L484-L489) | [0.5](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L3) |
| Click then dwell time, continuous (`ContClickDwellTimeWeight`) | [0.385](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L588-L593) | [0.4](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L60-L65) |
| Click (`ClickWeight`) | [0.274](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L516) | [0.3](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L18) |
| Open link (`OpenLinkWeight`) | [0.2](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L517) | [0.2](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L19) |
| Photo expand (`PhotoExpandWeight`) | [0.05](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L504-L509) | [0.05](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L6-L11) |
| Dwell, yes or no (`DwellWeight`) | [0.05](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L538) | [0.05](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L40) |
| Quoted-post click (`QuotedClickWeight`) | [0.05](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L540-L545) | [0.05](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L42-L47) |
| Post unexplored (`PostUnexploredWeight`) | [0.015](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L558-L563) | [0.02](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L90-L95) |
| Dwell time, continuous (`ContDwellTimeWeight`) | [0.0075](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L582-L587) | [0.004](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L54-L59) |
| Video open (`VideoOpenWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L510-L515) | [0.07](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L12-L17) |
| Profile click (`ProfileClickWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L518-L523) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L20-L25) |
| Video quality view (`VqvWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L524) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L26) |
| Quoted-post video quality view (`QuotedVqvWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L546-L551) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L48-L53) |
| Post video (`PostVideoWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L564-L569) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L102-L107) |
| Grok analyze (`GrokAnalyzeWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L570-L575) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L108-L113) |
| Completion (`CompletionWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L576-L581) | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L114-L119) |
| Video continuation (`VideoContinuationWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L66-L71) |
| User video continuation (`UserVideoContinuationWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L72-L77) |
| Profile visit seconds (`ProfileVisitSecsWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L78-L83) |
| Not dwelled, a predicted quick skip (`NotDwelledWeight`) | [-0.02](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L614-L619) | [-0.02](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L145-L150) |
| Block author (`BlockAuthorWeight`) | [-31.2](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L601-L606) | [-31.2](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L132-L137) |
| Not interested (`NotInterestedWeight`) | [-55.72](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L595-L600) | [-47.52](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L126-L131) |
| Mute author (`MuteAuthorWeight`) | [-58.8](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L607-L612) | [-58.8](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L138-L143) |
| Report (`ReportWeight`) | [-234.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L613) | [-234.0](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L144) |

> **Caveat.**
> These are published defaults, which may differ from what runs live.
> Upstream says it runs scripts that set its defaults to the primary production values, and gives `home-mixer/params/param.rs` as its example
> ([README L430-L432](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/README.md#L430-L432)).
> It does not say the same about `vm-ranker/params.rs`, and which copy serves live traffic is unknown.
> Each weight multiplies a *predicted probability* (or predicted value), not a raw count,
> as upstream's own comment explains ([`param.rs` L455-L483](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L455-L483)),
> so these numbers cannot be read as "N likes cancel one report".
> Boost, out-of-network factor and video-carousel parameters are separate and not listed here.
> See [Known limits](METHODOLOGY.md#known-limits).
<!-- weights-table:end -->

## Disclaimer

This is an unofficial, independent project. It is not affiliated with, endorsed by, or sponsored by
X Corp. or xAI. It describes the public code as published. The public repository may lag or lead
what runs in production, and values can differ between experiments and the published defaults, so
treat everything here as a reading of the published code, not a guarantee of how the live feed
behaves. Code excerpts are short quotes from the Apache-2.0 licensed upstream repository, with
links to the source.

## How to cite

To cite this tracker, use the **Cite this repository** button in the sidebar, or the metadata in [CITATION.cff](CITATION.cff).

## License

Writeups in this repository are licensed under [CC BY 4.0](LICENSE). Quoted code excerpts remain under the Apache License 2.0 of the upstream [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) repository. [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) is adapted from the Contributor Covenant 3.0 and remains under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

SPDX-License-Identifier: CC-BY-4.0
