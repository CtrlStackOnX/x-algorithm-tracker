---
title: "vm-ranker now scores posts itself with updated weights, adjusts for each viewer's habits, and gives the unexplored-post bonus to posts from accounts you don't follow"
summary: "vm-ranker now computes the score itself with weights synced to home-mixer (like 0.708, not interested -55.72), turns on per-viewer debiasing, and extends the small unexplored-post bonus to out-of-network posts."
date: 2026-12-05
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/e7afa63da5c74739873b29ba8eda293a731f5d78...e19d150d054046b0df526ebd21ac50d818167626
  - https://github.com/xai-org/x-algorithm/commit/e19d150d054046b0df526ebd21ac50d818167626
upstream_ref: e19d150d054046b0df526ebd21ac50d818167626
compared_to: e7afa63da5c74739873b29ba8eda293a731f5d78
confidence: medium
---

# vm-ranker now scores posts itself with updated weights, adjusts for each viewer's habits, and gives the unexplored-post bonus to posts from accounts you don't follow

Upstream commit [`e19d150d`](https://github.com/xai-org/x-algorithm/commit/e19d150d054046b0df526ebd21ac50d818167626) (committed 2026-12-05 18:50 UTC), compared with
[`e7afa63d`](https://github.com/xai-org/x-algorithm/compare/e7afa63da5c74739873b29ba8eda293a731f5d78...e19d150d054046b0df526ebd21ac50d818167626). It touches 65 files; most of it is safety-label caching
(`safety-label-source/`), visibility-filtering client plumbing, and abuse-enforcement tests. The
ranking-relevant parts are below. Upstream's own README was updated in the same commit to say that
`vm-ranker/` now "applies user debiasing, computes the weighted value-model score, and reorders
candidates with DPP", and that the weights live in both `vm-ranker/params.rs` and
`home-mixer/params/param.rs` (the latter "used by `home-mixer`'s local fallback scorer").

Updated 2026-12-06: Added that the same upstream commit changed the README sentence about syncing defaults to "the primary production values" so that it names `vm-ranker/params.rs` as well as `home-mixer/params/param.rs` ([README L432](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/README.md#L432); before: [L432 at e7afa63d](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/README.md#L432)). The README weights-table caveat, which said upstream did not say this about `vm-ranker/params.rs`, was corrected.

## What changed

### 1. vm-ranker computes the value-model score by default

[`vm-ranker/params.rs` L301-L306](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L301-L306):

```diff
 param!(
     ComputeValueModel,
     bool,
     "rust_home_mixer_vm_ranker_compute_value_model",
-    false
+    true
 );
```

Where it is read, [`vm-ranker/scoring/mod.rs` L47-L48](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/scoring/mod.rs#L47-L48):

```rust
let compute_value_model =
    req.compute_value_model || params.as_ref().is_some_and(|p| p.get(ComputeValueModel));
```

### 2. vm-ranker's weights changed, most now matching home-mixer

All in `vm-ranker/params.rs` at this commit (before → after). The file also gained the header
`// mirrored from config feature-switch defaults; last sync 2026-12-04T16:00:31Z`.

| Signal | Before | After | Lines |
| --- | ---: | ---: | --- |
| Like (`FavoriteWeight`) | 0.5 | 0.708 | [L4-L9](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L4-L9) |
| Click (`ClickWeight`) | 0.3 | 0.274 | [L24](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L24) |
| Share (`ShareWeight`) | 2.0 | 2.118 | [L33](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L33) |
| Dwell time, continuous (`ContDwellTimeWeight`) | 0.004 | 0.0075 | [L60-L65](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L60-L65) |
| Click then dwell time (`ContClickDwellTimeWeight`) | 0.4 | 0.385 | [L66-L71](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L66-L71) |
| Post unexplored (`PostUnexploredWeight`) | 0.02 | 0.015 | [L96-L101](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L96-L101) |
| Not interested (`NotInterestedWeight`) | -47.52 | -55.72 | [L132-L137](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L132-L137) |
| Video open (`VideoOpenWeight`) | 0.07 | 0.0 | [L18-L23](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L18-L23) |
| Video continuation (`VideoContinuationWeight`) | 0.0 | 0.005 | [L72-L77](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L72-L77) |
| Profile visit seconds (`ProfileVisitSecsWeight`) | 0.0 | 0.01 | [L84-L89](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L84-L89) |

The first eight now equal the home-mixer values, which did not change in this commit (see the
[Current key weights](../README.md#current-key-weights) table). Video continuation and profile
visit seconds are defined only in vm-ranker.

### 3. The unexplored-post bonus now also applies to out-of-network posts

[`vm-ranker/params.rs` L102-L107](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L102-L107):

```diff
 param!(
     PostUnexploredIncludeOutOfNetwork,
     bool,
     "rust_home_mixer_post_unexplored_include_out_of_network",
-    false
+    true
 );
```

What it gates (unchanged code), [`xai-value-model/scoring.rs` L147-L152](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/xai-value-model/scoring.rs#L147-L152):

```rust
let post_unexplored_weight =
    if weights.post_unexplored_include_out_of_network || candidate.in_network == Some(true) {
        weights.post_unexplored
    } else {
        0.0
    };
```

### 4. Per-viewer debiasing is switched on

`vm-ranker/params.rs`:
[`UserDebiasEnabled` false → true (L363-L368)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L363-L368),
[`UserDebiasAlpha` 0.0 → 1.0 (L369-L374)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L369-L374),
[`UserDebiasClipLogit` 2.0 → 1.0 (L375-L380)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L375-L380),
[`UserDebiasHeads` "" → "fav,reply,retweet,quote,click,share,share_copylink,share_dm" (L381-L386)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L381-L386),
[`UserDebiasMaxArtifactAgeSecs` 3600.0 → 86400.0 (L399-L404)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L399-L404).

The switch is checked in [`vm-ranker/scoring/debias.rs`](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/scoring/debias.rs), whose entry
point is `recenter(...)` and which returns early when `UserDebiasEnabled` is false.

### 5. DPP window settings got values, but the window itself is still off

[`DppWindowHalfDistance` 0.0 → 2.5 (L333-L338)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L333-L338) and
[`DppWindowSidLambda` 0.0 → 0.5 (L339-L344)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L339-L344). The window size
[`DppWindow` is still `0` (L332)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L332), and
[`vm-ranker/scoring/mod.rs` L65-L72](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/scoring/mod.rs#L65-L72) maps `0` to no window, so these two
values have no effect at the published defaults.

### 6. Video completion now multiplies video continuation instead of adding its own term

[`xai-value-model/scoring.rs` L128-L136 and L211-L218](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/xai-value-model/scoring.rs#L128-L218): `completion` is now a
clamped probability, and the `video_continuation` term is multiplied by
`(1.0 + weights.completion * completion)`; the separate `("completion", completion)` term was removed.
`CompletionWeight` is still `0.0` in both files, so at the published defaults the multiplier is 1.

### 7. Smaller home-mixer and enforcement changes

- [`EnableImmersiveEngagementCounts` false → true (`home-mixer/params/param.rs` L1138-L1143)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/params/param.rs#L1138-L1143).
- New, off by default: [`EnableOrganicSameAuthorAdFilter` (L1326-L1331)](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/params/param.rs#L1326-L1331), backed by the new
  [`home-mixer/filters/organic_same_author_ad_filter.rs`](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/filters/organic_same_author_ad_filter.rs).
- New video-carousel backoff params (`VideoCarouselBackoffIgnoredCount` 0, `VideoCarouselBackoffMinutes` 240,
  `VideoCarouselBackoffViewsSinceMs` 0; [L1600-L1617](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/params/param.rs#L1600-L1617)).
- Invited-reply logic for the abuse-enforcement service moved into a new crate,
  [`abuse-enforcement-service/invited-core/src/lib.rs` L116-L154](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/lib.rs#L116-L154).
  A reply counts as invited when the parent post typed-mentions the replier, replies to them, quotes
  them, or the replier owns the thread; a reply to one's own post is `NotInvited`. Invited and
  unknown verdicts block the action ([L69-L71](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/lib.rs#L69-L71)).
  The service now also reads mentions inside long posts (note tweets) and fails closed when it cannot.

## Why it matters for ranking (interpretation)

- **Which weights count got clearer.** With `ComputeValueModel` on, the vm-ranker service now produces
  the weighted score using its own copy of the weights, and that copy now matches home-mixer for the
  main signals. Earlier entries noted the two files disagreed; that gap is mostly closed. Likes count a
  bit more than vm-ranker's old 0.5, and a predicted "not interested" costs more (-55.72).
- **Dwell matters a little more.** Continuous dwell time nearly doubled in vm-ranker (0.004 → 0.0075),
  and time spent on the author's profile after viewing a post (`ProfileVisitSecsWeight` 0.01) is now a
  small positive signal. Posts people actually stop and read, and that make people look at who wrote
  them, should gain slightly.
- **Small out-of-network bonus.** The unexplored-post bonus (0.015) now reaches posts from accounts the
  viewer does not follow. The weight is small, so this is a nudge, not a boost.
- **Debiasing evens out viewers' habits.** Our reading is that `recenter` adjusts each viewer's
  predicted likes, replies, reposts, quotes, clicks and shares against that viewer's usual rate, so a
  post is not favored just because it is being shown to someone who engages with everything. The
  code here does not show the debias model itself, so the exact effect is not visible.
- **Video:** video open no longer counts in vm-ranker; a small continuation weight (0.005) does.
- **Not visible:** live traffic splits, the debias model, and whether vm-ranker's result fully
  replaces home-mixer's score in every request path.

## What to do differently

- Keep writing posts and replies worth reading to the end: one clear idea with real detail, not
  filler. Dwell and profile time both gained a little.
- Make your profile pay off a visit: a clear bio and a pinned post that shows what you post about.
- Avoid anything that earns "not interested" taps (off-topic posts to the wrong crowd, bait). That
  penalty got heavier in vm-ranker.
- Don't chase likes from people who like everything; debiasing likely discounts them. Engagement
  from people who rarely engage is worth more.
- For video posters: opens alone no longer count in vm-ranker; watch time does a little.
- Nothing changes for when or how often to post.

## Confidence

medium: every value above is a literal in the diff and upstream's README confirms vm-ranker now
computes the score, but the debias model and live experiment splits are not in the repo.
