---
title: "Duplicate-content check switched on in vm-ranker: repeats of the same post, quote or media are dropped from one feed"
summary: "vm-ranker now keeps only the highest-scored copy when several candidates share the same original post, quoted post or media (including identical images). Affects quote posts, reposts and reused media. No weight changed."
date: 2026-12-09
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/b69f594d9f89fbf80c45f57fc27737135c07f450...26cc435747ccf318aa57aba1aa4d0e2960405f91
  - https://github.com/xai-org/x-algorithm/commit/26cc435747ccf318aa57aba1aa4d0e2960405f91
upstream_ref: 26cc435747ccf318aa57aba1aa4d0e2960405f91
compared_to: b69f594d9f89fbf80c45f57fc27737135c07f450
confidence: high
---

# Duplicate-content check switched on in vm-ranker: repeats of the same post, quote or media are dropped from one feed

Upstream commit [`26cc4357`](https://github.com/xai-org/x-algorithm/commit/26cc435747ccf318aa57aba1aa4d0e2960405f91) (committed 2026-12-10 02:49 UTC), compared with
[`b69f594d`](https://github.com/xai-org/x-algorithm/compare/b69f594d9f89fbf80c45f57fc27737135c07f450...26cc435747ccf318aa57aba1aa4d0e2960405f91).
It touches 47 files.
Most of it is model-training and GPU-kernel code in `phoenix/xrex/`, safety-label probing, and visibility-filtering metrics, rules and tests.
Both parameter files were re-synced (header now `last sync 2026-12-09T16:00:34Z`).
No per-signal weight value changed; the ranking-relevant parts are below.

## What changed

### 1. vm-ranker's content dedup is on by default

[`vm-ranker/params.rs` L351-L356](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/params.rs#L351-L356):

```diff
 param!(
     ContentDedupEnabled,
     bool,
     "rust_home_mixer_vm_ranker_content_dedup_enabled",
-    false
+    true
 );
```

The MD5 option it uses was already on ([L357-L362](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/params.rs#L357-L362), `ContentDedupUseMd5` = `true`).

### 2. home-mixer now sends the inputs the dedup needs

[`home-mixer/params/param.rs` L736-L741](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/params/param.rs#L736-L741):

```diff
 param!(
     VMRankerSendContentDedupInputs,
     bool,
     "rust_home_mixer_vm_ranker_send_content_dedup_inputs",
-    false
+    true
 );
```

With this on, home-mixer adds a candidate's quoted post id, media ids, media MD5 hashes and media source post ids to what it sends to vm-ranker
([`vm_ranker_debias_payload.rs` L54-L56 and L68-L81](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/scorers/vm_ranker_debias_payload.rs#L54-L81)),
for candidates that quote a post or carry media ([`vm_ranker_request.rs` L143-L145](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/scorers/vm_ranker_request.rs#L143-L145)).

### 3. What the dedup does (code unchanged, now active)

[`vm-ranker/scoring/content_dedup.rs` L23-L100](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/content_dedup.rs#L23-L100) walks the candidates from highest score to lowest.
A candidate's score is cleared (`scores[idx] = None`, [L85](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/content_dedup.rs#L85)) when a higher-scored candidate in the same request already used:

- the same original post (a repost counts as its original, [L43-L47](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/content_dedup.rs#L43-L47)), the same quoted post, or the same media source post ([L68-L72](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/content_dedup.rs#L68-L72));
- otherwise, the same media id ([L73-L76](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/content_dedup.rs#L73-L76));
- otherwise, a media file with the same MD5 hash, that is, a byte-identical upload ([L77-L82](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/content_dedup.rs#L77-L82)).

It runs after the negativity demotion and before the critic step and final ordering
([`vm-ranker/scoring/mod.rs` L99-L101 and L119-L121](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/mod.rs#L99-L121)).
On the non-DPP path a cleared score becomes `0.0` ([L122](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/vm-ranker/scoring/mod.rs#L122)).

### 4. Smaller video-carousel changes

In [`home-mixer/params/param.rs`](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/params/param.rs):
`VideoCarouselSeeLessOftenHideHours` went from `72` to `720` ([L1624-L1629](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/params/param.rs#L1624-L1629)),
`VideoCarouselEmbeddingDedupeThreshold` from `0.72` to `0.75` ([L1672-L1677](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/params/param.rs#L1672-L1677)),
and `VideoCarouselEmbeddingVersion` from `"v8_search_1"` to `"v8_search_video_1"` ([L1690-L1695](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/params/param.rs#L1690-L1695)).

### Other parts of the commit

A new `DesTweetDetail` visibility level was added ([`levels.rs` L418-L445](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/visibility-filtering/rules/levels.rs#L418-L445)); it is not one of the For You home levels.
The rest is training code, metrics, tests and refactors with no ranking effect visible in the repo.

### Weight values

No weight value changed, and no weight line moved.
The [Current key weights](../README.md#current-key-weights) table was re-pinned to this commit.

## Why it matters for ranking (interpretation)

- Within one feed load, only one copy of the same content survives: if a viewer's candidates include a post and someone's quote of it, or several reposts or quotes of it, the lower-scored ones drop out.
  home-mixer already has repost dedup filters (for example [`retweet_deduplication_filter.rs`](https://github.com/xai-org/x-algorithm/blob/26cc435747ccf318aa57aba1aa4d0e2960405f91/home-mixer/filters/retweet_deduplication_filter.rs)); quotes and shared media are the new part.
- A quote post now competes with the post it quotes. If the original scores higher for that viewer (likely when it is big and viral), the quote is the one that disappears.
- Reused media is caught too: the same media id, media shown from another post, or a byte-identical re-upload of an image or video. Re-posting a popular screenshot or meme file can lose out to whoever already scored higher with it.
- Plain text posts and replies with your own new media are not affected, since they share no post or media id with anything else.
- The video-carousel changes mean a "see less often" tap hides the carousel for 30 days instead of 3, and its near-duplicate check is slightly stricter. That affects the carousel, not how ordinary posts are scored.
- Not visible in the repo: how often this triggers live, and whether live overrides keep it on.

## What to do differently

- Use your own screenshots, photos and charts instead of re-uploading images that are already going around.
- Quoting a big viral post gives you less than before, because the original usually wins the slot. Add your take as a reply to it, or make an original post that does not need the quote.
- Quoting a smaller post, where your quote may score higher than the original for your followers, is less affected.
- Otherwise nothing: weights did not change, so replies, quotes and shares still count as before.

## Confidence

high: both switches are literal default flips in the diff, and the dedup logic is plain in `content_dedup.rs`.
medium on the impact: how often candidate sets contain duplicates, and live overrides, are not visible in the repo.
