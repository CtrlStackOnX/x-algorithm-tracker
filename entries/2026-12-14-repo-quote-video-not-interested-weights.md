---
title: "Quote weight up from 5 to 7, post-video weight switched on at 25, and \"Not interested\" penalty raised to -61.8"
summary: "Both weight copies changed: a predicted quote now counts 7.0 instead of 5.0, the post-video signal goes from 0 to 25.0, and the \"Not interested\" penalty goes from -55.72 to -61.8. Affects quote-worthy posts and posts people tend to hide."
date: 2026-12-14
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/0045f531483f4797cfba9f326aa1faec5931761d...613091db2800fe843e3a3957eb3edf44e71215aa
  - https://github.com/xai-org/x-algorithm/commit/613091db2800fe843e3a3957eb3edf44e71215aa
upstream_ref: 613091db2800fe843e3a3957eb3edf44e71215aa
compared_to: 0045f531483f4797cfba9f326aa1faec5931761d
confidence: high
---

# Quote weight up from 5 to 7, post-video weight switched on at 25, and "Not interested" penalty raised to -61.8

Upstream commit [`613091db`](https://github.com/xai-org/x-algorithm/commit/613091db2800fe843e3a3957eb3edf44e71215aa) (committed 2026-12-15 02:14 UTC), compared with
[`0045f531`](https://github.com/xai-org/x-algorithm/compare/0045f531483f4797cfba9f326aa1faec5931761d...613091db2800fe843e3a3957eb3edf44e71215aa).
It touches 99 files.
Most of it is model-training and checkpoint code in `phoenix/`, safety-label source and visibility-filtering plumbing, video safety flows in `grox/`, ads brand safety, and the "Under the Hood" debug view.
Both parameter files were re-synced (header now `last sync 2026-12-14T16:00:36Z`).
Three per-signal weights changed, the same way in both files.

## What changed

### 1. Weight values (both copies)

| Signal | Before | After | home-mixer | vm-ranker |
| --- | --- | --- | --- | --- |
| Quote (`QuoteWeight`) | 5.0 | 7.0 | [L552](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L552) | [L47](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/vm-ranker/params.rs#L47) |
| Post video (`PostVideoWeight`) | 0.0 | 25.0 | [L577-L582](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L577-L582) | [L108-L113](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/vm-ranker/params.rs#L108-L113) |
| Not interested (`NotInterestedWeight`) | -55.72 | -61.8 | [L608-L613](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L608-L613) | [L132-L137](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/vm-ranker/params.rs#L132-L137) |

```diff
-param!(QuoteWeight, f64, "rust_home_mixer_quote_weight", 5.0);
+param!(QuoteWeight, f64, "rust_home_mixer_quote_weight", 7.0);
```

```diff
     PostVideoWeight,
     f64,
     "rust_home_mixer_post_video_weight",
-    0.0
+    25.0
```

```diff
     NotInterestedWeight,
     f64,
     "rust_home_mixer_not_interested_weight",
-    -55.72
+    -61.8
```

The post-video head is a server-side label: `ServerTweetPostVideo`, listed under `"IsPostedVideo"` in the training labels
([`phoenix/xrex/data/recsys/constants.py` L86-L88](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/phoenix/xrex/data/recsys/constants.py#L86-L88)).
The value model multiplies its predicted score by the weight like every other head
([`xai-value-model/scoring.rs` L261-L264](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/xai-value-model/scoring.rs#L261-L264)), and the weight is counted in the positive-weight sum used to normalize scores
([`xai-value-model/weights.rs` L78](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/xai-value-model/weights.rs#L78)).
The code does not say in words what event the label records.

### 2. Other parameter changes in `home-mixer/params/param.rs`

- `MaxSeqLengthScoring` went from `1024` to `2048` ([L1368-L1373](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L1368-L1373)).
  It sets how many of the viewer's past actions are fetched for the scoring model
  ([`scoring_sequence_query_hydrator.rs` L106](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/query_hydrators/scoring_sequence_query_hydrator.rs#L106)).
- `RescoreCachedPostsOnExplicitRefresh` was renamed `RescoreCachedPostsAlways` (default still `false`, [L860-L865](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L860-L865)); when on, cached posts are rescored on every request, not only on a pull-to-refresh
  ([`cached_posts_query_hydrator.rs` L49](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/query_hydrators/cached_posts_query_hydrator.rs#L49)).
- New switches, all with defaults that change nothing yet: `EnablePostHeadsCard` and `EnableExactPostHeads` (`false`, [L890-L901](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L890-L901)), `EnableAdsBrandSafetySfaScore` (`false`, [L1254-L1259](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L1254-L1259)), and `Experiment9Fou:0` added to the shadow-traffic rates ([L105](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L105)).
- `PhoenixAuthorCountsClusters` (new, [L1175-L1180](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/params/param.rs#L1175-L1180)) lists two experiment clusters that send author-level engagement counts to the ranking model; other clusters omit them
  ([`phoenix_request.rs` L259-L275](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/home-mixer/util/phoenix_request.rs#L259-L275)).

### 3. Other parts of the commit

vm-ranker can now load an alternative per-viewer debias model (`UserDebiasUseAltArtifact`, default `false`, [`vm-ranker/params.rs` L405-L410](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/vm-ranker/params.rs#L405-L410)), and its debug output can list every head's contribution.
Visibility filtering now logs limited-action policies only for posts actually served.
The rest is training code, safety tooling, ads, metrics, tests and refactors with no ranking effect visible in the repo.

The [Current key weights](../README.md#current-key-weights) table and the `weights` field in `latest.json` were regenerated at this commit.

## Why it matters for ranking (interpretation)

- **Quotes count 40% more.** A predicted quote is now worth 7.0, above a reply (5.0) and a DM share (5.0), behind only copy-link share (20.0) and the new post-video head. Posts that people want to quote with their own take gain the most.
  The duplicate-content check from the 2026-12-09 entry still applies: a quote of a big post can lose its slot to the original.
- **Post video is now one of the largest positive weights.** The training label is named `IsPostedVideo`; our best reading is that it marks posts that carry a video the author posted, but the repo does not define it, so treat this as a guess.
  How much 25.0 moves a post depends on how often the model predicts this label. Upstream's own comment says the weights mix how much an action is valued with how rare it is ([`scoring.rs` L30-L32](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/xai-value-model/scoring.rs#L30-L32)), so a large weight on a rare label may move scores less than it looks.
- **"Not interested" hurts about 11% more.** Posts the model expects viewers to hide are pushed down harder.
- **A longer viewer history (1024 to 2048 actions)** gives the model more context per viewer. It does not favor any kind of post by itself.
- Not visible in the repo: whether live overrides use these defaults, and how often each head fires.

## What to do differently

- Write posts that invite a quote with a take (a clear claim, a number, a result people want to react to), not just a like. Do not ask for quotes outright; that is engagement bait.
- If you can make short original videos (a screen recording, a demo, a benchmark run), test them. This is a guess until the label's meaning is clearer.
- Avoid posts that a cold audience will hide: off-topic hot takes, repeated self-promotion, or the same post again. The penalty for that grew.
- Replies still count 5.0, unchanged. If replies are your main growth path, nothing about them changed here.

## Confidence

high on the facts: all three weights are literal default changes in both parameter files.
medium on the quote and "Not interested" impact; low on what the post-video label means and how much it moves real posts, since the label is not documented and live overrides are not visible.
