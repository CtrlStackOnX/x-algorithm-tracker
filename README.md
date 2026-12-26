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
| 2026-12-26 | repo | Three video safety filters raised from 64 to 128 likes, and deluxe category reasoning gated at 128 likes | [entries/2026-12-26-repo-video-safety-filter-threshold-128.md](entries/2026-12-26-repo-video-safety-filter-threshold-128.md) |
| 2026-12-24 | repo | Reply-spam model threshold lowered to 75k followers, and cached posts can now rescore after "Not interested" | [entries/2026-12-24-repo-reply-spam-threshold-and-dont-like-rescore.md](entries/2026-12-24-repo-reply-spam-threshold-and-dont-like-rescore.md) |
| 2026-12-22 | repo | Six "dormant in-network" weights wired in at 0, video-carousel dedupe broadened, and new filter changes | [entries/2026-12-22-repo-dormant-in-network-weights-and-filters.md](entries/2026-12-22-repo-dormant-in-network-weights-and-filters.md) |
| 2026-12-18 | repo | "Post unexplored" weight up from 0.015 to 0.02, and pasted videos now inherit video-quality labels | [entries/2026-12-18-repo-unexplored-weight-and-video-quality.md](entries/2026-12-18-repo-unexplored-weight-and-video-quality.md) |
| 2026-12-17 | repo | "Predicted time on Home in the next 5 minutes" switched on in ranking at weight 0.000225 | [entries/2026-12-17-repo-future-time-5m-on.md](entries/2026-12-17-repo-future-time-5m-on.md) |
| 2026-12-16 | repo | The invited-reply skip now walks up the thread: up to 8 posts, plus the thread's first post | [entries/2026-12-16-repo-invited-reply-ancestor-walk.md](entries/2026-12-16-repo-invited-reply-ancestor-walk.md) |
| 2026-12-16 | repo | New "predicted time on Home in the next 5 minutes" signal wired into ranking at weight 0, and a same-device "already seen" filter added but off | [entries/2026-12-16-repo-future-time-5m-signal.md](entries/2026-12-16-repo-future-time-5m-signal.md) |
| 2026-12-14 | repo | Quote weight up from 5 to 7, post-video weight switched on at 25, and "Not interested" penalty raised to -61.8 | [entries/2026-12-14-repo-quote-video-not-interested-weights.md](entries/2026-12-14-repo-quote-video-not-interested-weights.md) |
| 2026-12-12 | repo | Replying under a quote of your post, or in a thread you started, now also skips the reply-spam labels (Dec 5 release catch-up) | [entries/2026-12-12-repo-invited-reply-quote-thread-owner.md](entries/2026-12-12-repo-invited-reply-quote-thread-owner.md) |
| 2026-12-09 | repo | Duplicate-content check switched on in vm-ranker: repeats of the same post, quote or media are dropped from one feed | [entries/2026-12-09-repo-content-dedup-on.md](entries/2026-12-09-repo-content-dedup-on.md) |
| 2026-12-09 | repo | Soft-NSFW filter for out-of-network posts is switched back off, two days after it was turned on | [entries/2026-12-09-repo-soft-nsfw-oon-filter-off.md](entries/2026-12-09-repo-soft-nsfw-oon-filter-off.md) |
| 2026-12-07 | repo | Soft-NSFW posts from accounts you don't follow are now filtered out of For You by default, and a new critic score is wired in but switched off | [entries/2026-12-07-repo-soft-nsfw-oon-filter-on.md](entries/2026-12-07-repo-soft-nsfw-oon-filter-on.md) |
| 2026-12-05 | repo | vm-ranker now scores posts itself with updated weights, adjusts for each viewer's habits, and gives the unexplored-post bonus to posts from accounts you don't follow | [entries/2026-12-05-repo-vm-ranker-scores-with-new-weights.md](entries/2026-12-05-repo-vm-ranker-scores-with-new-weights.md) |
| 2026-12-04 | repo | Posts labeled as reply, share or click bait now lose those predicted signals in ranking | [entries/2026-12-04-repo-engagement-bait-heads-excluded.md](entries/2026-12-04-repo-engagement-bait-heads-excluded.md) |
| 2026-12-04 | repo | Dec 2-3 release catch-up: replying back is exempt from reply-spam labels, and the engagement-bait path was wired up a day before it was switched on | [entries/2026-12-04-repo-dec-2-3-release-catch-up.md](entries/2026-12-04-repo-dec-2-3-release-catch-up.md) |
| 2026-12-03 | repo | Baseline: how For You ranking works as of commit f8902ae4 | [entries/2026-12-03-repo-baseline.md](entries/2026-12-03-repo-baseline.md) |

## Current key weights

<!-- weights-table:start -->
**As of upstream commit [`303c941a`](https://github.com/xai-org/x-algorithm/commit/303c941ad2758d42e51c1224782d25782e9dcdb6) on 2026-12-24.**
Every value was read from the code at that commit, and links to its exact lines.
A dash means the parameter is not defined in that file.
Sorted by the home-mixer value, highest first.

| Signal | home-mixer | vm-ranker |
| --- | ---: | ---: |
| Post video (`PostVideoWeight`) | [25.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L583-L588) | [25.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L150-L155) |
| Share via copy link (`ShareViaCopyLinkWeight`) | [20.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L551-L556) | [20.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L40-L45) |
| Quote (`QuoteWeight`) | [7.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L558) | [7.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L47) |
| Reply (`ReplyWeight`) | [5.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L509) | [5.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L10) |
| Share via DM (`ShareViaDmWeight`) | [5.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L545-L550) | [5.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L34-L39) |
| Follow author (`FollowAuthorWeight`) | [4.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L571-L576) | [4.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L132-L137) |
| Share (`ShareWeight`) | [2.118](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L544) | [2.118](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L33) |
| Repost (`RetweetWeight`) | [1.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L522) | [1.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L11) |
| Like (`FavoriteWeight`) | [0.708](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L503-L508) | [0.708](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L4-L9) |
| Click then dwell time, continuous (`ContClickDwellTimeWeight`) | [0.385](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L607-L612) | [0.385](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L66-L71) |
| Click (`ClickWeight`) | [0.274](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L535) | [0.274](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L24) |
| Open link (`OpenLinkWeight`) | [0.2](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L536) | [0.2](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L25) |
| Photo expand (`PhotoExpandWeight`) | [0.05](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L523-L528) | [0.05](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L12-L17) |
| Dwell, yes or no (`DwellWeight`) | [0.05](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L557) | [0.05](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L46) |
| Quoted-post click (`QuotedClickWeight`) | [0.05](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L559-L564) | [0.05](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L48-L53) |
| Post unexplored (`PostUnexploredWeight`) | [0.02](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L577-L582) | [0.02](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L138-L143) |
| Dwell time, continuous (`ContDwellTimeWeight`) | [0.0075](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L601-L606) | [0.0075](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L60-L65) |
| Video open (`VideoOpenWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L529-L534) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L18-L23) |
| Profile click (`ProfileClickWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L537-L542) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L26-L31) |
| Video quality view (`VqvWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L543) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L32) |
| Quoted-post video quality view (`QuotedVqvWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L565-L570) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L54-L59) |
| Grok analyze (`GrokAnalyzeWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L589-L594) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L156-L161) |
| Critic adjustment (off by default) (`CriticWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L495-L500) |
| Completion (`CompletionWeight`) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L595-L600) | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L162-L167) |
| Video continuation (`VideoContinuationWeight`) | — | [0.005](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L72-L77) |
| User video continuation (`UserVideoContinuationWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L78-L83) |
| Profile visit seconds (`ProfileVisitSecsWeight`) | — | [0.01](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L84-L89) |
| Predicted Home time, next 5 min (`FutureTime5mWeight`) | — | [0.000225](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L90-L95) |
| Dormant in-network like (`DormantInNetworkFavoriteWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L96-L101) |
| Dormant in-network dwell (`DormantInNetworkDwellWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L102-L107) |
| Dormant in-network large dwell (`DormantInNetworkLargeDwellWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L108-L113) |
| Dormant in-network large like (`DormantInNetworkLargeFavoriteWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L114-L119) |
| Dormant in-network repost (`DormantInNetworkRetweetWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L120-L125) |
| Dormant in-network like or repost (`DormantInNetworkFavoriteOrRetweetWeight`) | — | [0.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L126-L131) |
| Not dwelled, a predicted quick skip (`NotDwelledWeight`) | [-0.02](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L633-L638) | [-0.02](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L193-L198) |
| Block author (`BlockAuthorWeight`) | [-31.2](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L620-L625) | [-31.2](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L180-L185) |
| Mute author (`MuteAuthorWeight`) | [-58.8](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L626-L631) | [-58.8](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L186-L191) |
| Not interested (`NotInterestedWeight`) | [-61.8](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L614-L619) | [-61.8](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L174-L179) |
| Report (`ReportWeight`) | [-234.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L632) | [-234.0](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs#L192) |

> **Caveat.**
> These are published defaults, which may differ from what runs live.
> Upstream says it runs scripts that set its defaults to the primary production values, and names both `home-mixer/params/param.rs` and `vm-ranker/params.rs` as examples
> ([README L430-L432](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/README.md#L430-L432)).
> Upstream describes the `vm-ranker` copy as used by the vm-ranker scoring service and the `home-mixer` copy as used by home-mixer's local fallback scorer
> ([README L368](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/README.md#L368)). Live experiment splits are not in the code.
> Each weight multiplies a *predicted probability* (or predicted value), not a raw count,
> as upstream's own comment explains ([`param.rs` L474-L502](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L474-L502)),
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
