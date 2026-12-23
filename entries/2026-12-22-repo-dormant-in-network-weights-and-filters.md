---
title: "Six \"dormant in-network\" weights wired in at 0, video-carousel dedupe broadened, and new filter changes"
summary: "Six dormant in-network weights landed at 0.0, video-carousel topic dedupe broadened from 3 levels to 1, returning users left the new-user engagement filter, and an AU/GB gambling filter plus quote share-bait propagation were wired in."
date: 2026-12-22
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/commit/7e15606a396122627075f34345461fa9090c8ac2
  - https://github.com/xai-org/x-algorithm/compare/706805eb64838b32149655d53aad106794f71122...7e15606a396122627075f34345461fa9090c8ac2
upstream_ref: 7e15606a396122627075f34345461fa9090c8ac2
compared_to: 706805eb64838b32149655d53aad106794f71122
confidence: high
---

# Six "dormant in-network" weights wired in at 0, video-carousel dedupe broadened, and new filter changes

## What changed

Between [`706805e`](https://github.com/xai-org/x-algorithm/commit/706805eb64838b32149655d53aad106794f71122) and [`7e15606`](https://github.com/xai-org/x-algorithm/commit/7e15606a396122627075f34345461fa9090c8ac2) ([compare](https://github.com/xai-org/x-algorithm/compare/706805eb64838b32149655d53aad106794f71122...7e15606a396122627075f34345461fa9090c8ac2)), no existing per-signal ranking weights changed value, but six new per-signal weights were wired in at `0.0`, one live video-carousel default changed, one live new-user filter condition changed, and two new off-by-default ranking/filtering controls landed.

### 1. Six new "dormant in-network" value-model weights added at `0.0`

- [`vm-ranker/params.rs` L96-L131](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/vm-ranker/params.rs#L96-L131) adds six `f64` weight parameters, all defaulting to `0.0`:
  - `DormantInNetworkFavoriteWeight` (`rust_home_mixer_dormant_in_network_favorite_weight`)
  - `DormantInNetworkDwellWeight` (`rust_home_mixer_dormant_in_network_dwell_weight`)
  - `DormantInNetworkLargeDwellWeight` (`rust_home_mixer_dormant_in_network_large_dwell_weight`)
  - `DormantInNetworkLargeFavoriteWeight` (`rust_home_mixer_dormant_in_network_large_favorite_weight`)
  - `DormantInNetworkRetweetWeight` (`rust_home_mixer_dormant_in_network_retweet_weight`)
  - `DormantInNetworkFavoriteOrRetweetWeight` (`rust_home_mixer_dormant_in_network_favorite_or_retweet_weight`)
- In [`xai-value-model/scoring.rs` L75-L85](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/xai-value-model/scoring.rs#L75-L85) and [L291-L332](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/xai-value-model/scoring.rs#L291-L332), these terms apply **only** to in-network candidates (`candidate.in_network == Some(true)`); out-of-network candidates get `0.0`:

```rust
fn dormant_in_network_term(
    candidate: &CandidateScoringInputs,
    score: Option<f64>,
    weight: f64,
) -> f64 {
    if candidate.in_network != Some(true) {
        return 0.0;
    }
    let term = apply(score, weight);
    if term.is_finite() { term } else { 0.0 }
}
```

- [`home-mixer/scorers/phoenix_scorer.rs` L316-L331](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/scorers/phoenix_scorer.rs#L316-L331) populates the six scores from existing Phoenix `ActionName` prediction slots (`ClientNotificationOpen`, `ClientNotificationClick`, `ClientNotificationDismiss`, `ClientNotificationImpression`, `ClientAppEnter`, and `ClientProfileClick`).

### 2. Video-carousel semantic deduplication broadened from 3 levels to 1

- [`home-mixer/params/param.rs` L1743-L1748](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/params/param.rs#L1743-L1748) lowers `VideoCarouselSemanticIdDedupeLevels` (`rust_home_mixer_video_carousel_semantic_id_dedupe_levels`) from `3` to `1`.
- In [`home-mixer/util/video_carousel.rs` L233-L236](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/util/video_carousel.rs#L233-L236), `take_distinct` skips any vertical video whose `semantic_id_prefix(semantic_id_dedupe_levels)` matches a video already picked for the carousel. Shortening the prefix from 3 levels to 1 makes the match coarser.

### 3. `NewUserMinEngagementFilter` dropped returning ("resurrected") users and added a scoring-sequence cap

- [`home-mixer/params/param.rs` L1137-L1142](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/params/param.rs#L1137-L1142) removes `NewUserMinEngagementFilterMaxResurrectionAgeSecs` (previously `1800`) and adds `NewUserMinEngagementFilterMaxScoringSeqLength` (default `0`, meaning no cap).
- [`home-mixer/filters/new_user_min_engagement_filter.rs` L154-L159](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/filters/new_user_min_engagement_filter.rs#L154-L159) and [L281-L295](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/filters/new_user_min_engagement_filter.rs#L281-L295) change `enable()` from `within_account_age(query) || within_resurrection_window(query)` to `within_account_age(query) && below_max_scoring_seq_length(query)`.

### 4. Quoted posts can inherit `PROMOTES_SHARES` share-ineligibility in `vm-ranker` (off by default)

- [`home-mixer/params/param.rs` L729-L734](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/params/param.rs#L729-L734) adds `VMRankerPropagateQuotedPromotesShares` (`rust_home_mixer_vm_ranker_propagate_quoted_promotes_shares`, default `false`).
- When enabled, [`home-mixer/scorers/vm_ranker.rs` L204-L231](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/scorers/vm_ranker.rs#L204-L231) also fetches safety labels for `quoted_tweet_id` and [`home-mixer/scorers/vm_ranker_engagement_labels.rs` L75-L78](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/scorers/vm_ranker_engagement_labels.rs#L75-L78) propagates `ineligible.share` (`PROMOTES_SHARES`) onto the quote post.

### 5. New `LicensedGamblingContentFilter` for opted-out viewers in AU and GB

- [`home-mixer/filters/licensed_gambling_content_filter.rs` L27-L64](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/filters/licensed_gambling_content_filter.rs#L27-L64) and [`home-mixer/params/param.rs` L1973-L2040](https://github.com/xai-org/x-algorithm/blob/7e15606a396122627075f34345461fa9090c8ac2/home-mixer/params/param.rs#L1973-L2040) add a filter (default `false`, comment notes feature-switch rules turn it on for viewers in `AU, GB`) that drops unfollowed posts, reposts, quotes, and replies with an ancestor from 55 listed licensed gambling accounts when the viewer has opted out of gambling content. The same list is also filtered out of `PushToHomeSource` and `WhoToFollowSource`. Followed gambling accounts are kept.

## Why it matters for ranking (interpretation)

- **Dormant in-network weights (watch item, no immediate effect):** Because all six `DormantInNetwork*Weight` values are `0.0`, they do not change For You scores today. The code does not say what "dormant" means in the training labels, but the name and the `candidate.in_network == Some(true)` gate strongly suggest X is preparing to give separate ranking weight to predicted engagement from followed accounts (likely for returning/dormant viewers or dormant follower relationships). If any of these weights turn non-zero in a later commit, in-network posts would get an extra boost over out-of-network posts.
- **Video-carousel topic diversity (live now):** Lowering `VideoCarouselSemanticIdDedupeLevels` from `3` to `1` means the vertical video carousel now keeps at most one video per top-level semantic cluster instead of per narrower 3-level subtopic. That should make the video carousel more topically varied, and makes competing inside a crowded video niche slightly harder if a higher-scoring video already holds that top-level cluster slot.
- **Returning users and low-engagement posts (live now):** Removing `within_resurrection_window` from `NewUserMinEngagementFilter` means returning users who come back after an absence are no longer restricted by the minimum-engagement threshold on out-of-network posts; only brand-new accounts (within 30 minutes of creation, and optionally below a scoring-sequence length) still hit it.
- **Quoting share-bait posts (off by default):** Once `VMRankerPropagateQuotedPromotesShares` is flipped on, quoting a post flagged as `PROMOTES_SHARES` will strip share-score eligibility from your quote post too—closing a loophole where quote-tweeting share-bait bypassed the label.
- **Gambling opt-out filter (AU/GB):** Only affects the 55 listed gambling accounts (and replies/quotes/reposts touching them) for opted-out viewers in AU/GB who do not follow those accounts.
- **What the code does not tell us:** Whether any of the six dormant in-network weights or `VMRankerPropagateQuotedPromotesShares` are already turned on in live experiments via feature switches, or how the Phoenix model's dormant in-network heads were trained.

## What to do differently

- **No major change to daily posting or replying today.** All existing engagement weights (likes, replies, quotes, shares, video, negative signals) are unchanged, and the six new dormant in-network weights are `0.0`.
- **Avoid quoting obvious share-bait posts** ("repost this to win", "RT if you agree", etc.). Even though `VMRankerPropagateQuotedPromotesShares` defaults to `false`, X is actively wiring up quote-level propagation of `PROMOTES_SHARES` labels.
- **For vertical video creators:** With carousel deduplication now using only 1 semantic-ID level instead of 3, standing out on a distinct topic matters more than piling onto the exact same trending video theme.

## Confidence

**High** for what changed in the code: every weight literal, default value, and filter condition is directly visible in the diff at commit [`7e15606`](https://github.com/xai-org/x-algorithm/commit/7e15606a396122627075f34345461fa9090c8ac2). **Medium** for the practical impact of the dormant in-network heads and quote share-bait propagation, because their live experiment status is controlled by server-side feature switches not included in the repository.
