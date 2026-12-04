---
title: "Posts labeled as reply, share or click bait now lose those predicted signals in ranking"
summary: "A switch that is now on by default removes predicted replies, shares or clicks from the score of a post labeled as reply, share or click bait; posts without those labels are scored as before."
date: 2026-12-04
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/f8902ae4badffed982cf2fabc7fbbf27123c8a96...e7afa63da5c74739873b29ba8eda293a731f5d78
  - https://github.com/xai-org/x-algorithm/commit/e7afa63da5c74739873b29ba8eda293a731f5d78
upstream_ref: e7afa63da5c74739873b29ba8eda293a731f5d78
compared_to: f8902ae4badffed982cf2fabc7fbbf27123c8a96
confidence: medium
---

# Posts labeled as reply, share or click bait now lose those predicted signals in ranking

Upstream commit [`e7afa63d`](https://github.com/xai-org/x-algorithm/commit/e7afa63da5c74739873b29ba8eda293a731f5d78) (committed
2026-12-04 05:55 UTC), compared with [`f8902ae4`](https://github.com/xai-org/x-algorithm/compare/f8902ae4badffed982cf2fabc7fbbf27123c8a96...e7afa63da5c74739873b29ba8eda293a731f5d78). It touches 82 files; most of it is
serving infrastructure (embedding tables, checkpoint storage, CUDA and attention kernels) that does
not change ranking. The ranking-relevant parts are below.

Updated 2026-12-04: Clarified that the 0.5 / 2.0 / 0.3 figures are the vm-ranker copy of the weights, not the home-mixer headline defaults, and that share-via-copy-link (20.0) is the largest published weight, not reply.

## What changed

### 1. The "exclude ineligible engagement heads" switch is now on by default

[`vm-ranker/params.rs` L339-L344](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L339-L344):

```diff
 param!(
     ExcludeIneligibleEngagementHeads,
     bool,
     "rust_home_mixer_vm_ranker_exclude_ineligible_engagement_heads",
-    false
+    true
 );
```

What the switch does (unchanged code, now active by default),
[`vm-ranker/scoring/value_model.rs` L216-L240](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/scoring/value_model.rs#L216-L240):

```rust
if payload.reply_ineligible {
    scores.reply_score = None;
}
if payload.share_ineligible {
    scores.share_score = None;
    scores.share_via_dm_score = None;
    scores.share_via_copy_link_score = None;
}
if payload.click_ineligible {
    scores.click_score = None;
    scores.click_dwell_time = None;
}
```

Where the flags come from,
[`home-mixer/scorers/vm_ranker_engagement_labels.rs` L16-L23](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/scorers/vm_ranker_engagement_labels.rs#L16-L23):

```rust
reply: labels.contains_key(&SafetyLabelType::PROMOTES_REPLIES),
share: labels.contains_key(&SafetyLabelType::PROMOTES_SHARES),
click: labels.contains_key(&SafetyLabelType::PROMOTES_CLICKS),
```

The labels are already sent to the ranker by default
([`home-mixer/params/param.rs` L706-L711](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L706-L711),
`rust_home_mixer_vm_ranker_send_engagement_ineligible` = `true`). The upstream test
`ineligible_engagement_heads_are_left_out_of_the_score` in
[`vm-ranker/scoring/mod.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/scoring/mod.rs#L486) checks that a flagged post's score
equals the full score minus that head's weighted contribution.

For scale, this switch lives in the vm-ranker's copy of the weights
([`vm-ranker/params.rs` L3-L39](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L3-L39)):

```rust
param!(FavoriteWeight, f64, "rust_home_mixer_favorite_weight", 0.5);
param!(ReplyWeight, f64, "rust_home_mixer_reply_weight", 5.0);
param!(ClickWeight, f64, "rust_home_mixer_click_weight", 0.3);
param!(ShareWeight, f64, "rust_home_mixer_share_weight", 2.0);
param!(ShareViaCopyLinkWeight, f64, "rust_home_mixer_share_via_copy_link_weight", 20.0);
```

Those defaults differ from the home-mixer headline values in the
[baseline entry](2026-12-03-repo-baseline.md) (`favorite` 0.708, `share` 2.118, `click` 0.274;
see [`home-mixer/params/param.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L484-L525)).
Reply is 5.0 in both copies. Share-via-copy-link is 20.0 in both, and is the largest published
weight. This tracker uses the home-mixer numbers as the headline weights.

### 2. Smaller changes

- **Quote-post safety pass always runs.** The `VF_QUOTE_PASS` env switch (default `off`) and the
  `QuotePassMode` enum were removed; [`visibility-filtering/post_evaluator.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/visibility-filtering/post_evaluator.rs)
  now runs the quoted-post pass whenever the safety level asks for it, and
  [`evaluate_tweets.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/visibility-filtering/evaluate_tweets.rs) serves its re-renders:
  ```diff
  -        let mut rerendered = match self.quote_pass {
  -            QuotePassMode::Serve => quote_passes.ran(),
  -            QuotePassMode::Off | QuotePassMode::Shadow => &[],
  -        }
  +        let mut rerendered = quote_passes.ran().iter().peekable();
  ```
- **Gambling content withheld by local law is now dropped in home timeline hydration.**
  [`visibility-filtering/rules/levels.rs` L401](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/visibility-filtering/rules/levels.rs#L401):
  `+        &[&REGULATED_GOODS_GAMBLING_DROP_LOCAL_LAWS_WITHHELD],`
- **New soft-NSFW filter for viewers who don't consume NSFW, off by default.**
  [`home-mixer/filters/non_nsfw_consumer_soft_nsfw_filter.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/filters/non_nsfw_consumer_soft_nsfw_filter.rs)
  removes out-of-network posts labeled soft NSFW from For You for viewers not classed as NSFW
  consumers, gated by `rust_home_mixer_enable_non_nsfw_consumer_soft_nsfw_filter` = `false`.
- Shadow-traffic and logging only (no effect on what is served): `Experiment4Fou:0` → `Experiment4Fou:0.3`
  in shadow traffic, a new `rust_home_mixer_phoenix_ranker_followed_users_size` param (default `0`)
  that only records a metric in `phoenix_scorer.rs`, and `rust_home_mixer_user_actions_cluster_id`
  default `"Fou"` → `""`.

## Why it matters for ranking (interpretation)

- Item 1 is the real change. A post carrying X's `PROMOTES_REPLIES`, `PROMOTES_SHARES` or
  `PROMOTES_CLICKS` safety label no longer gets credit for its predicted replies, shares, or
  clicks and click dwell in the value model. The reply weight is 5.0 in both the vm-ranker and
  home-mixer copies, so losing that head is likely a large drop for a post that leans on replies.
  A share-bait flag also drops the copy-link head, which is weighted 20.0 in both copies.
- The names suggest these labels mark engagement bait ("reply with your…", "RT if…", "click the
  link to see…"). **The repo does not show how or when the labels are assigned**, so which posts get
  flagged is not visible here.
- Unflagged posts are scored exactly as before. Likes, reposts, dwell and follows still count for
  flagged posts.
- The switch flipped in the published defaults. Production may already have had it on through an
  experiment, or may differ.
- Item 2's gambling and quote changes affect only posts that already break those visibility rules.
  The soft-NSFW filter does nothing until it is switched on.

## What to do differently

- Drop explicit asks for engagement: "reply with…", "drop a 🔥 if…", "RT so others see it",
  "click the link to find out". If a post gets one of these labels, it gives up the very signal it
  was asking for.
- Earn replies the normal way: a real question you want answered, a concrete result people can
  compare with, or a take people want to add to. Replies are still weighted heavily for posts that
  aren't flagged.
- For links, describe what's behind the link plainly instead of a curiosity-gap teaser.
- For most creators who don't use bait, nothing else changes.

## Confidence

medium: the switch and what it does are literal in the diff and covered by an upstream test, but
which posts receive the `PROMOTES_*` labels is decided outside this repo, and the published defaults
may differ from what runs live.
