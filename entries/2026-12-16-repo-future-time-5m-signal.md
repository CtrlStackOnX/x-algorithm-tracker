---
title: "New \"predicted time on Home in the next 5 minutes\" signal wired into ranking at weight 0, and a same-device \"already seen\" filter added but off"
summary: "A new ranking signal for how long a post is predicted to keep you on Home over the next 5 minutes is wired in at weight 0.0, so it changes nothing yet. A filter that hides posts already seen on other accounts on the same device is added, off."
date: 2026-12-16
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/613091db2800fe843e3a3957eb3edf44e71215aa...716b683178296a7b109de7c3b16273d7d2ebb040
  - https://github.com/xai-org/x-algorithm/commit/716b683178296a7b109de7c3b16273d7d2ebb040
upstream_ref: 716b683178296a7b109de7c3b16273d7d2ebb040
compared_to: 613091db2800fe843e3a3957eb3edf44e71215aa
confidence: high
---

# New "predicted time on Home in the next 5 minutes" signal wired into ranking at weight 0, and a same-device "already seen" filter added but off

Upstream commit [`716b6831`](https://github.com/xai-org/x-algorithm/commit/716b683178296a7b109de7c3b16273d7d2ebb040) (committed 2026-12-16 05:28 UTC), compared with
[`613091db`](https://github.com/xai-org/x-algorithm/compare/613091db2800fe843e3a3957eb3edf44e71215aa...716b683178296a7b109de7c3b16273d7d2ebb040).
It touches 144 files.
Most of it is safety-label caching, visibility filtering for search, abuse-enforcement reply checks, and model-training code in `phoenix/`.
Both parameter files were re-synced (header now `last sync 2026-12-15T16:00:45Z`).
No existing per-signal weight changed value. One new per-signal weight was added, at `0.0`.

## What changed

### 1. New weight: predicted time on Home over the next 5 minutes (`FutureTime5mWeight`)

A new parameter in `vm-ranker/params.rs` ([L90-L95](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/vm-ranker/params.rs#L90-L95)):

```diff
+param!(
+    FutureTime5mWeight,
+    f64,
+    "rust_home_mixer_future_time_5m_weight",
+    0.0
+);
```

It is not defined in `home-mixer/params/param.rs`.

How it is computed when the weight is not zero:

- home-mixer reads a new continuous prediction from the ranking model (output index 4) and multiplies it by 300 seconds
  ([`home-mixer/scorers/phoenix_scorer.rs` L38-L39](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/scorers/phoenix_scorer.rs#L38-L39),
  [L323-L324](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/scorers/phoenix_scorer.rs#L323-L324)).
- vm-ranker only fills in the term when the weight is not zero
  ([`vm-ranker/scoring/value_model.rs` L264-L266](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/vm-ranker/scoring/value_model.rs#L264-L266)).
- Each post's predicted seconds are centered: the average across all candidates in that request is subtracted
  ([`xai-value-model/scoring.rs` L300-L314](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/xai-value-model/scoring.rs#L300-L314)).
- The centered seconds are multiplied by the weight and added as a new term, `future_time_5m`; a missing or non-finite value counts as 0
  ([`xai-value-model/scoring.rs` L67-L73](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/xai-value-model/scoring.rs#L67-L73), [L277](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/xai-value-model/scoring.rs#L277)).

```rust
pub fn set_future_time_5m_centered_secs(candidates: &mut [CandidateScoringInputs]) {
    ...
    let mean = (count > 0).then(|| sum / f64::from(count));
    ...
        c.future_time_5m_centered_secs = secs.zip(mean).map(|(secs, mean)| secs - mean);
```

With the default of `0.0`, the term is always 0 and ranking does not change.

### 2. New "seen on another account on this device" filter (off)

`EnableCrossAccountSeenFilter` defaults to `false` ([`home-mixer/params/param.rs` L1751-L1756](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/params/param.rs#L1751-L1756)).
When on, home-mixer looks up up to 5 other accounts used on the same device
([`cross_account_seen_query_hydrator.rs` L14](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/query_hydrators/cross_account_seen_query_hydrator.rs#L14),
[L56-L62](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/query_hydrators/cross_account_seen_query_hydrator.rs#L56-L62)),
loads their Home impression filters, and the previously-seen filter drops posts already shown to those accounts
([`previously_seen_posts_filter.rs` L19](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/filters/previously_seen_posts_filter.rs#L19)).
A related switch, `EnableCrossPlatformServedIds`, is also new and `false` ([L1550-L1555](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/params/param.rs#L1550-L1555)).

### 3. Other parts of the commit

- home-mixer now sends three video-quality labels (third-party watermark, static or near-static, not high resolution) to vm-ranker in the experiment payload
  ([`vm_ranker_engagement_labels.rs` L40-L59](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/scorers/vm_ranker_engagement_labels.rs#L40-L59)).
  Nothing in `vm-ranker/` or `xai-value-model/` reads them for scoring at this commit.
- `Experiment4Fou` shadow-traffic rate went from `0.3` to `0` ([`home-mixer/params/param.rs` L118](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/home-mixer/params/param.rs#L118)). Shadow traffic does not change what users see.
- The rest is safety-label caching, search visibility rules, abuse-enforcement reply-chain checks, training code, metrics, tests and refactors, with no For You ranking effect visible in the repo.

The [Current key weights](../README.md#current-key-weights) table and the `weights` field in `latest.json` were regenerated at this commit.
The new row is `FutureTime5mWeight` (vm-ranker `0.0`); several vm-ranker line numbers moved by 6 lines because of the insert, with no value changes.

## Why it matters for ranking (interpretation)

- Today: nothing. The weight is `0.0`, so the term is 0 for every post.
- If the weight is raised later, posts the model predicts will keep a viewer on Home longer over the next 5 minutes than the other candidates in the same request would rank higher, and below-average ones lower, because the value is centered on the request average.
  That would reward posts that lead to more scrolling and reading afterwards, not only a single reaction. The code does not say what exactly the model learned to predict beyond the name and the 300-second scale.
- The video-quality labels look like groundwork for scoring or experiments on watermarked, static or low-resolution video. That is a guess; no scoring code uses them yet.
- The same-device filter, if switched on, would mainly affect people who run several accounts on one phone. It is off.

## What to do differently

Nothing yet. No weight that is switched on changed.
If you post video, uploading your own original, sharp footage rather than reposted clips with someone else's watermark is already good practice, and this commit hints X is starting to label the difference.

## Confidence

high for the facts: the new weight is a literal `0.0` in the diff and the filter switch is a literal `false`.
low for any future effect: whether and when these are switched on is not visible in the repo.
