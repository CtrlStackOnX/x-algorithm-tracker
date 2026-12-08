---
title: "Soft-NSFW posts from accounts you don't follow are now filtered out of For You by default, and a new critic score is wired in but switched off"
summary: "For You now drops out-of-network posts labeled soft NSFW for viewers not marked as NSFW consumers (switch flipped to true). A new critic score adjustment is in vm-ranker but its weight is 0.0, so it does nothing yet."
date: 2026-12-07
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/e19d150d054046b0df526ebd21ac50d818167626...c0101e4d732a6dd950a7eddcb428405a01565365
  - https://github.com/xai-org/x-algorithm/commit/c0101e4d732a6dd950a7eddcb428405a01565365
upstream_ref: c0101e4d732a6dd950a7eddcb428405a01565365
compared_to: e19d150d054046b0df526ebd21ac50d818167626
confidence: high
---

# Soft-NSFW posts from accounts you don't follow are now filtered out of For You by default, and a new critic score is wired in but switched off

Upstream commit [`c0101e4d`](https://github.com/xai-org/x-algorithm/commit/c0101e4d732a6dd950a7eddcb428405a01565365) (committed 2026-12-08 04:09 UTC), compared with
[`e19d150d`](https://github.com/xai-org/x-algorithm/compare/e19d150d054046b0df526ebd21ac50d818167626...c0101e4d732a6dd950a7eddcb428405a01565365).
It touches 183 files.
Most of it is visibility-filtering rule refactoring and tests, checkpoint serving in `phoenix/`, safety-label caching, and abuse-enforcement plumbing.
Both parameter files were re-synced (header now `last sync 2026-12-07T16:00:33Z`).
No per-signal weight value changed; the ranking-relevant parts are below.

## What changed

### 1. The soft-NSFW filter for non-NSFW viewers is now on by default

[`home-mixer/params/param.rs` L1114-L1119](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/home-mixer/params/param.rs#L1114-L1119):

```diff
 param!(
     EnableNonNsfwConsumerSoftNsfwFilter,
     bool,
     "rust_home_mixer_enable_non_nsfw_consumer_soft_nsfw_filter",
-    false
+    true
 );
```

The filter runs only on For You requests that are not topic requests, and only for viewers who are not labeled `SOME_CONSUMER` or `HEAVY_CONSUMER` of NSFW content
([`non_nsfw_consumer_soft_nsfw_filter.rs` L9-L21](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/home-mixer/filters/non_nsfw_consumer_soft_nsfw_filter.rs#L9-L21)).
It removes a post only when it is out-of-network and carries the soft-NSFW [label](../GLOSSARY.md#label-safety-label)
([L33-L35](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/home-mixer/filters/non_nsfw_consumer_soft_nsfw_filter.rs#L33-L35)):

```rust
FilterResult::partition(candidates, |c| {
    !(c.in_network == Some(false) && c.soft_nsfw == Some(true))
})
```

It sits in the Phoenix candidate pipeline's filter list, right after the new-user soft-NSFW filter
([`phoenix_candidate_pipeline.rs` L476](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs#L476)).
The label lookup it depends on (`soft_nsfw_label_hydrator.rs`) gained a cache in the same commit: 30 seconds for posts under 5 minutes old, 5 minutes otherwise, and it still skips authors the viewer follows.

### 2. Ads from an author who already appears organically are dropped

[`home-mixer/params/param.rs` L1338-L1343](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/home-mixer/params/param.rs#L1338-L1343) flips `EnableOrganicSameAuthorAdFilter` from `false` to `true`.
The filter removes an **ad** whose author is also the author, reposter, or an ancestor-thread author of an organic post in the same feed response
([`organic_same_author_ad_filter.rs` L14-L37](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/home-mixer/filters/organic_same_author_ad_filter.rs#L14-L37)).
Organic posts are never removed by it.

### 3. A new "critic" score adjustment exists in vm-ranker, switched off

New params in [`vm-ranker/params.rs` L447-L458](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/vm-ranker/params.rs#L447-L458):

```rust
param!(CriticWeight, f64, "rust_home_mixer_vm_ranker_critic_weight", 0.0);
param!(CriticPoolTopK, u32, "rust_home_mixer_vm_ranker_critic_pool_top_k", 200);
```

(shown on one line each here; multi-line in the file).
The new [`vm-ranker/scoring/critic.rs`](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/vm-ranker/scoring/critic.rs) runs after negativity demotion and content dedup
([`scoring/mod.rs` L101](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/vm-ranker/scoring/mod.rs#L101), [L121](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/vm-ranker/scoring/mod.rs#L121)).
It returns early when the weight is `0.0` ([L14-L18](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/vm-ranker/scoring/critic.rs#L14-L18)).
When on, it takes the top `CriticPoolTopK` scored posts, reads a per-post `critic_value`, and shifts each score by its standardized critic value
([L65](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/vm-ranker/scoring/critic.rs#L65)):

```rust
let adjusted = s + weight * score_sd * (v - mean) / crit_sd;
```

home-mixer gained matching switches for a cached critic, also off by default:
`EnableCachedCritic` `false` and `CachedCriticTopK` `300`
([`param.rs` L375-L386](https://github.com/xai-org/x-algorithm/blob/c0101e4d732a6dd950a7eddcb428405a01565365/home-mixer/params/param.rs#L375-L386)).
The README weights table now lists `CriticWeight` (0.0, vm-ranker only).

### Weight values

No weight value changed.
Only home-mixer line numbers moved (by 12 lines, from the new params above); the [Current key weights](../README.md#current-key-weights) table was re-pinned to this commit.

## Why it matters for ranking (interpretation)

- The soft-NSFW change is a real distribution change for out-of-network reach: for most viewers (anyone not labeled as an NSFW consumer, including viewers with no label), a soft-NSFW-labeled post can no longer reach them in For You unless they follow the author.
  Followers still see it. The code does not show how the soft-NSFW label is assigned or how many viewers carry each consumption level.
- The ad filter affects advertisers, not organic posts.
- The critic does nothing at a weight of 0.0. The code does not say what the critic model predicts.
  Its presence, plus the home-mixer caching path, suggests it is being prepared for an experiment; that is a guess.

## What to do differently

- If you rely on reach from people who don't follow you, avoid content likely to be labeled soft NSFW (suggestive images, borderline thumbnails). It is now filtered for most of that audience, not just new users.
- For ordinary tech, news or hobby accounts: nothing changes. Keep doing what earns replies, quotes and shares.
- Watch `CriticWeight` in future commits. If it becomes non-zero, a new model's opinion will start moving scores.

## Confidence

high: both switches are literal default flips in the diff, and the critic is gated by a literal `0.0` weight with an early return.
Live experiment overrides and production rollout are not visible in the repo.
