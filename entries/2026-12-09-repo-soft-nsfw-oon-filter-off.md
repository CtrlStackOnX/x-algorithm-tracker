---
title: "Soft-NSFW filter for out-of-network posts is switched back off, two days after it was turned on"
summary: "The For You filter that dropped soft-NSFW posts from accounts a viewer doesn't follow is off by default again (true back to false). No ranking weight changed."
date: 2026-12-09
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/c0101e4d732a6dd950a7eddcb428405a01565365...b69f594d9f89fbf80c45f57fc27737135c07f450
  - https://github.com/xai-org/x-algorithm/commit/b69f594d9f89fbf80c45f57fc27737135c07f450
upstream_ref: b69f594d9f89fbf80c45f57fc27737135c07f450
compared_to: c0101e4d732a6dd950a7eddcb428405a01565365
confidence: high
---

# Soft-NSFW filter for out-of-network posts is switched back off, two days after it was turned on

Upstream commit [`b69f594d`](https://github.com/xai-org/x-algorithm/commit/b69f594d9f89fbf80c45f57fc27737135c07f450) (committed 2026-12-09 08:11 UTC), compared with
[`c0101e4d`](https://github.com/xai-org/x-algorithm/compare/c0101e4d732a6dd950a7eddcb428405a01565365...b69f594d9f89fbf80c45f57fc27737135c07f450).
It touches 188 files.
Most of it is visibility-filtering rule refactoring and tests, safety-label caching, `thunder` post-store work, and model-training code in `phoenix/xrex/`.
Both parameter files were re-synced (header now `last sync 2026-12-09T00:49:33Z`).
No per-signal weight value changed; the ranking-relevant parts are below.

## What changed

### 1. The soft-NSFW filter for non-NSFW viewers is off by default again

[`home-mixer/params/param.rs` L1114-L1119](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/params/param.rs#L1114-L1119):

```diff
 param!(
     EnableNonNsfwConsumerSoftNsfwFilter,
     bool,
     "rust_home_mixer_enable_non_nsfw_consumer_soft_nsfw_filter",
-    true
+    false
 );
```

This reverses the default flip described in [the 2026-12-07 entry](2026-12-07-repo-soft-nsfw-oon-filter-on.md).
The filter code itself is unchanged: when the switch is on, it drops out-of-network posts carrying the soft-NSFW [label](../GLOSSARY.md#label-safety-label) for For You viewers not labeled `SOME_CONSUMER` or `HEAVY_CONSUMER`
([`non_nsfw_consumer_soft_nsfw_filter.rs` L9-L21](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/filters/non_nsfw_consumer_soft_nsfw_filter.rs#L9-L21)).
With the default at `false`, `enable()` returns false and the filter does not run unless a live override turns it on.

### 2. Report counts for the new-user engagement filter come from a different field

[`engagement_counts_hydrator.rs` L50](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/candidate_hydrators/engagement_counts_hydrator.rs#L50):

```diff
-                    report_count: c.report_count,
+                    report_count: c.server_report_count,
```

In home-mixer, `report_count` is read by the new-user minimum-engagement filter
([`new_user_min_engagement_filter.rs` L301](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/filters/new_user_min_engagement_filter.rs#L301)).

### 3. Ads and video-carousel knobs (not organic ranking)

New ad-placement params `AdsUserStateFirstAdAfterPosts` (default `vec![]`), `AdsTopFirstAdAfterPosts` (`0`) and `AdsLaterKeepPct` (`100`)
([L1265-L1270](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/params/param.rs#L1265-L1270), [L1307-L1318](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/params/param.rs#L1307-L1318)).
`VideoCarouselBackoffViewsSinceMs` was replaced by `VideoCarouselBackoffScheduleMinutes` (default `vec![]`)
([L1648-L1653](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/params/param.rs#L1648-L1653)), with a new `video_carousel_backoff_schedule_query_hydrator.rs`.
A shadow-traffic rate, `Experiment25Fou`, went from `0` to `0.3` ([L108](https://github.com/xai-org/x-algorithm/blob/b69f594d9f89fbf80c45f57fc27737135c07f450/home-mixer/params/param.rs#L108)); shadow traffic mirrors requests for testing.

### Weight values

No weight value changed, and no weight line moved.
The [Current key weights](../README.md#current-key-weights) table was re-pinned to this commit.

## Why it matters for ranking (interpretation)

- Out-of-network reach for soft-NSFW-labeled posts is back to how it was before 2026-12-07 by default.
  A quick on-then-off flip suggests a test or a rollback; the repo does not say which, and live overrides are not visible.
- The report-count source change only matters for the new-user filter. The code does not show how `server_report_count` differs from `report_count`.
- The ad and carousel changes affect ad slots and the video carousel, not how organic posts are scored.

## What to do differently

- For ordinary tech, news or hobby accounts: nothing. Keep doing what earns replies, quotes and shares.
- If you post borderline content, don't read this as an all-clear: the filter still exists and can be switched on again at any time.

## Confidence

high: the switch is a literal default flip in the diff, and no weight literal changed.
Live experiment overrides and production rollout are not visible in the repo.
