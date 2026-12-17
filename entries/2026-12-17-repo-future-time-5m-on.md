---
title: "\"Predicted time on Home in the next 5 minutes\" switched on in ranking at weight 0.000225"
summary: "The ranking signal for how long a post is predicted to keep you on Home over the next 5 minutes, added at weight 0 a day earlier, is now switched on at 0.000225 per second above the feed's average. No other weight changed."
date: 2026-12-17
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/716b683178296a7b109de7c3b16273d7d2ebb040...309040d8cd96f381f322f477d33d231975821a98
  - https://github.com/xai-org/x-algorithm/commit/309040d8cd96f381f322f477d33d231975821a98
upstream_ref: 309040d8cd96f381f322f477d33d231975821a98
compared_to: 716b683178296a7b109de7c3b16273d7d2ebb040
confidence: high
---

# "Predicted time on Home in the next 5 minutes" switched on in ranking at weight 0.000225

Upstream commit [`309040d8`](https://github.com/xai-org/x-algorithm/commit/309040d8cd96f381f322f477d33d231975821a98) (committed 2026-12-17 18:05 UTC), compared with
[`716b6831`](https://github.com/xai-org/x-algorithm/compare/716b683178296a7b109de7c3b16273d7d2ebb040...309040d8cd96f381f322f477d33d231975821a98).
It touches 96 files.
Most of it is visibility-filtering and safety-label client refactoring, abuse-enforcement service changes, and model-training code in `phoenix/`.
Both parameter files were re-synced (header now `last sync 2026-12-16T16:00:39Z`).
One per-signal weight changed value. No other per-signal weight changed.

## What changed

### 1. `FutureTime5mWeight` goes from 0.0 to 0.000225

In `vm-ranker/params.rs` ([L90-L95](https://github.com/xai-org/x-algorithm/blob/309040d8cd96f381f322f477d33d231975821a98/vm-ranker/params.rs#L90-L95)):

```diff
 param!(
     FutureTime5mWeight,
     f64,
     "rust_home_mixer_future_time_5m_weight",
-    0.0
+    0.000225
 );
```

This is the signal added at `0.0` in [the 2026-12-16 entry](2026-12-16-repo-future-time-5m-signal.md). It is still not defined in `home-mixer/params/param.rs`.
The scoring code did not change in this commit. At this SHA:

- home-mixer reads the model's continuous output at index 4 and multiplies it by 300 seconds
  ([`home-mixer/scorers/phoenix_scorer.rs` L38-L39](https://github.com/xai-org/x-algorithm/blob/309040d8cd96f381f322f477d33d231975821a98/home-mixer/scorers/phoenix_scorer.rs#L38-L39),
  [L323-L324](https://github.com/xai-org/x-algorithm/blob/309040d8cd96f381f322f477d33d231975821a98/home-mixer/scorers/phoenix_scorer.rs#L323-L324)).
- vm-ranker computes the term only when the weight is not zero, which is now the case
  ([`vm-ranker/scoring/value_model.rs` L264-L266](https://github.com/xai-org/x-algorithm/blob/309040d8cd96f381f322f477d33d231975821a98/vm-ranker/scoring/value_model.rs#L264-L266)).
- Each post's predicted seconds have the average across that request's candidates subtracted
  ([`xai-value-model/scoring.rs` L300-L314](https://github.com/xai-org/x-algorithm/blob/309040d8cd96f381f322f477d33d231975821a98/xai-value-model/scoring.rs#L300-L314)).
- The centered seconds times the weight is added as the `future_time_5m` term; a missing or non-finite value counts as 0
  ([L67-L73](https://github.com/xai-org/x-algorithm/blob/309040d8cd96f381f322f477d33d231975821a98/xai-value-model/scoring.rs#L67-L73), [L277](https://github.com/xai-org/x-algorithm/blob/309040d8cd96f381f322f477d33d231975821a98/xai-value-model/scoring.rs#L277)).

### 2. Other changes in the parameter files (no ranking effect at defaults)

In `home-mixer/params/param.rs`:

- New `EnablePostHeadsSupplementaryFrame`, default `false`.
- The SimClusters candidate cap was a constant `MAX_RESULTS: usize = 800` in `home-mixer/sources/simclusters_source.rs`; it is now the param `SimclustersMaxResults` with default `800`, so the cap is unchanged.
- `TeacherActionIndices` gains index `47`, and a new `TeacherContinuousIndices` is `vec![0, 1, 2, 3, 4]`. These feed `home-mixer/side_effects/teacher_score_side_effect.rs`, a logging side effect, not the scorer.

```diff
-    vec![1, 4, 5, 6, 11, 12, 13, 14, 16, 17, 21, 23, 25, 29, 30, 32, 33, 37, 38, 39, 59]
+    vec![1, 4, 5, 6, 11, 12, 13, 14, 16, 17, 21, 23, 25, 29, 30, 32, 33, 37, 38, 39, 47, 59]
```

### 3. Not covered here

The visibility-filtering diff drops the per-label `limited_actions` lists from the appealable FOSNR notices in `visibility-filtering/rules/tweet_rules.rs`.
Whether those actions are still limited elsewhere is not clear from this diff, and it is not a ranking change, so it is only noted.

## Why it matters for ranking (interpretation)

- For the first time, the score includes a term for how long a post is predicted to keep the viewer on Home over the next five minutes, compared with the other posts in the same request.
  Posts predicted to keep people scrolling and reading score a bit higher; posts predicted to end the session (for example, sending people off-platform) score a bit lower.
- The term is small. Assuming the model output is a 0-1 fraction of the 5-minute window (which the 300-second scale suggests, but the repo does not state), the largest possible term is 300 × 0.000225 = 0.0675 either way.
  As an illustration only, a post predicted to keep someone 60 seconds longer than the batch average gets +0.0135. Compare a reply probability times the reply weight of 5.
- This is a session-length signal, not a per-post dwell signal: it rewards what the post does to the rest of the visit, not only time spent on the post. The code does not show how the model learns this.

## What to do differently

- Nothing big. The weight is tiny next to replies (5), quotes (7), and the negative signals.
- Small tilt: posts that make people keep reading on X (a thread, an image with the detail inline, a reply-worthy question with the answer in the post) fit this signal better than a bare outbound link.
- Keep doing what already scores: posts and replies people reply to, quote, or share.

## Confidence

high for the change itself: the new value is a literal constant in the diff, and the scoring path is unchanged code at this SHA.
low for the size of the effect: the model's output range and how the final score is used downstream are not shown.
