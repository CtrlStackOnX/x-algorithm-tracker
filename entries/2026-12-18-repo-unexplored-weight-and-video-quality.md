---
title: "\"Post unexplored\" weight up from 0.015 to 0.02, and pasted videos now inherit video-quality labels"
summary: "The unexplored-post bonus weight rose from 0.015 to 0.02 (+33%), and posts that paste another post's video now inherit its video-quality labels in vm-ranker; two new filter knobs were also wired in off."
date: 2026-12-18
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/309040d8cd96f381f322f477d33d231975821a98...706805eb64838b32149655d53aad106794f71122
  - https://github.com/xai-org/x-algorithm/commit/706805eb64838b32149655d53aad106794f71122
upstream_ref: 706805eb64838b32149655d53aad106794f71122
compared_to: 309040d8cd96f381f322f477d33d231975821a98
confidence: high
---

# "Post unexplored" weight up from 0.015 to 0.02, and pasted videos now inherit video-quality labels

Upstream commit [`706805eb`](https://github.com/xai-org/x-algorithm/commit/706805eb64838b32149655d53aad106794f71122) (committed 2026-12-18 05:32 UTC), compared with
[`309040d8`](https://github.com/xai-org/x-algorithm/compare/309040d8cd96f381f322f477d33d231975821a98...706805eb64838b32149655d53aad106794f71122).
It touches 121 files.
Most of the diff is refactoring across `visibility-filtering/`, removal of `safety-label-source/`,
`abuse-enforcement-service/` additions, and reply two-tower model work in `phoenix/xrex/`.
Both parameter files were re-synced (header now `last sync 2026-12-17T16:00:32Z`).
One per-signal weight changed value, one scoring-input lookup changed live behavior, and two new filter knobs were wired in off by default.

## What changed

### 1. `PostUnexploredWeight` raised from 0.015 to 0.02

In both `home-mixer/params/param.rs` ([L570-L575](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/params/param.rs#L570-L575))
and `vm-ranker/params.rs` ([L102-L107](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/vm-ranker/params.rs#L102-L107)):

```diff
 param!(
     PostUnexploredWeight,
     f64,
     "rust_home_mixer_post_unexplored_weight",
-    0.015
+    0.02
 );
```

No other per-signal weight changed.
`PostUnexploredIncludeOutOfNetwork` remains `true`
([`vm-ranker/params.rs` L108-L113](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/vm-ranker/params.rs#L108-L113)),
so the `post_unexplored` term continues to apply to both in-network and out-of-network candidates
([`xai-value-model/scoring.rs` L155-L160](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/xai-value-model/scoring.rs#L155-L160),
[L265-L268](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/xai-value-model/scoring.rs#L265-L268)).

### 2. Pasted-media posts now inherit the original post's video-quality labels in `VMRanker`

In `home-mixer/scorers/vm_ranker.rs` ([L185-L214](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/scorers/vm_ranker.rs#L185-L214),
[L228-L233](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/scorers/vm_ranker.rs#L228-L233))
and `home-mixer/scorers/vm_ranker_engagement_labels.rs` ([L31-L38](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/scorers/vm_ranker_engagement_labels.rs#L31-L38),
[L60-L63](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/scorers/vm_ranker_engagement_labels.rs#L60-L63)):

Previously, `VMRanker::fetch_engagement_labels` only looked up safety labels for `source_id(c)` (the post itself, or the retweeted post for a repost).
It now also collects `pasted_media_post_ids(c)` (each ID in `candidate.content_media.source_post_ids`), deduplicates IDs up to `EngagementLabelsMaxCandidates`,
and merges the original posts' `video_quality` flags onto the candidate via `PostLabels::with_video_quality_of`:

```rust
pasted_media_post_ids(c)
    .filter_map(|id| by_id.get(&id))
    .fold(own, |labels, original| {
        labels.with_video_quality_of(*original)
    })
```

The three flags in `VideoQualityLabels` are `VIDEO_HAS_THIRD_PARTY_WATERMARK`, `VIDEO_STATIC_OR_NEAR_STATIC`, and `VIDEO_NOT_HIGH_RES`.
Only `video_quality` is inherited from pasted-media source posts; `negative_sentiment` and `ineligible` flags are not copied from them.
Those three boolean flags are passed in the debias payload sent to `vm-ranker`
([`home-mixer/scorers/vm_ranker_debias_payload.rs` L69-L71](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/scorers/vm_ranker_debias_payload.rs#L69-L71)).

### 3. Two new filter knobs wired in (off by default)

- **Cross-account seen filter in-network exemption.** `PreviouslySeenPostsFilter` now splits the viewer's own bloom filters from `cross_account_bloom_filter_entries`
  and checks a new param `CrossAccountSeenInNetworkExemption` (default `"none"`; supports `"all"` or `"original_posts"` for non-repost in-network posts)
  ([`home-mixer/params/param.rs` L1774-L1785](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/params/param.rs#L1774-L1785),
  [`home-mixer/filters/previously_seen_posts_filter.rs` L18-L49](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/filters/previously_seen_posts_filter.rs#L18-L49)).
  `EnableCrossAccountSeenFilter` remains `false` by default.
- **Video carousel safety-label exclusion list.** `VideoCarouselFilter` now excludes candidates carrying any safety label listed in a new param `VideoCarouselExcludedSafetyLabels`
  (default `vec![]`)
  ([`home-mixer/params/param.rs` L1762-L1767](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/params/param.rs#L1762-L1767),
  [`home-mixer/filters/video_carousel_filter.rs` L40](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/filters/video_carousel_filter.rs#L40),
  [L56-L61](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/filters/video_carousel_filter.rs#L56-L61),
  [L85-L92](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/filters/video_carousel_filter.rs#L85-L92)).

### 4. Other parameter-file change (no ranking effect)

`ShadowTrafficPhoenixClusterRates` dropped `"Experiment20Fou:0.3"`
([`home-mixer/params/param.rs` L97-L119](https://github.com/xai-org/x-algorithm/blob/706805eb64838b32149655d53aad106794f71122/home-mixer/params/param.rs#L97-L119)),
which controls shadow-traffic sampling rather than live ranking.

## Why it matters for ranking (interpretation)

- **Slightly stronger push for unexplored posts.** Raising `PostUnexploredWeight` from 0.015 to 0.02 is a 33% bump to the exploration term for both in-network and out-of-network posts.
  It is still a very small weight compared with replies (5.0), quotes (7.0), copy-link shares (20.0), or post video (25.0), so it nudges fresh/less-tested posts a little higher rather than overriding engagement signals.
- **Closing a video-quality loophole on pasted videos.** Re-embedding someone else's video by pasting its post link no longer strips the original post's watermark, static-video, or low-resolution labels when home-mixer sends features to `vm-ranker`.
  Because `vm-ranker`'s downstream handling of those three payload booleans is not in this open-source repo, the exact penalty size is unknown, though the flags exist specifically to mark low-quality video.
- **Prep work for stricter video-carousel and cross-account filtering.** Neither new filter knob is active at default values, so they do not change default behavior yet,
  but they show X preparing to exclude specific safety labels from the video carousel and to keep in-network posts visible even if a viewer already saw them on another linked account.

## What to do differently

- **No major strategy shift from the weight bump.** A 0.005 increase on `PostUnexploredWeight` is a small tailwind for fresh posts from smaller accounts trying to get initial out-of-network impressions, but engagement signals (replies, quotes, shares) still dominate.
- **If you share video, upload clean, high-res, non-static clips without third-party watermarks** (such as TikTok/Reels logos), and avoid pasting low-quality or watermarked videos from other posts expecting them to score cleanly.
- **Keep focusing on reply-worthy and quote-worthy posts and replies.**

## Confidence

high for the code changes themselves: the weight literal, the pasted-media video-quality label inheritance, and both new filter parameters are directly in the diff.
low for the magnitude of the video-quality penalty and the unexplored-post impact: the downstream `vm-ranker` model's use of the three video-quality booleans and the distribution of `post_unexplored_score` are not in this repo.
