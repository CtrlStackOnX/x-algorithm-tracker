---
title: 'Reply-spam model threshold lowered to 75k followers, and cached posts can now rescore after "Not interested"'
summary: 'Replies on threads by accounts over 75,000 followers (down from 100,000) now route to the dedicated reply-spam model, and X wired up (off by default) rescoring cached For You posts after a viewer taps "Not interested".'
date: 2026-12-24
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/7e15606a396122627075f34345461fa9090c8ac2...303c941ad2758d42e51c1224782d25782e9dcdb6
  - https://github.com/xai-org/x-algorithm/commit/303c941ad2758d42e51c1224782d25782e9dcdb6
upstream_ref: 303c941ad2758d42e51c1224782d25782e9dcdb6
compared_to: 7e15606a396122627075f34345461fa9090c8ac2
confidence: high
---

# Reply-spam model threshold lowered to 75k followers, and cached posts can now rescore after "Not interested"

## What changed

Upstream commit [`303c941a`](https://github.com/xai-org/x-algorithm/commit/303c941ad2758d42e51c1224782d25782e9dcdb6) ([compare `7e15606a...303c941a`](https://github.com/xai-org/x-algorithm/compare/7e15606a396122627075f34345461fa9090c8ac2...303c941ad2758d42e51c1224782d25782e9dcdb6)) makes three ranking-relevant changes, while leaving all numeric scoring weights unchanged:

1. **Dedicated reply-spam model now covers threads from accounts with > 75,000 followers (down from 100,000).**
   In [`grox/flows/reply_spam/constants.py#L7`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/reply_spam/constants.py#L7), `GEMMA_REPLY_SPAM_MIN_FOLLOWERS` dropped from `100_000` to `75_000`:

   ```python
   GEMMA_REPLY_SPAM_MIN_FOLLOWERS = 75_000
   ```

   In [`grox/flows/reply_spam/classifier_simple_reply_scorer.py#L57-L67`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/reply_spam/classifier_simple_reply_scorer.py#L57-L67), `SimpleReplyScorer._sampler` checks the larger follower count of the thread's root author (`post.ancestors[0]`) and immediate parent author (`post.ancestors[-1]`). When that count is greater than `GEMMA_REPLY_SPAM_MIN_FOLLOWERS`, the reply is scored by the dedicated `oai-gemma4-26b-reply-spam` model instead of the general `oai-gemma4-26b-2` model.

2. **New hydrator to invalidate and rescore cached For You posts after a viewer taps "Not interested" (off by default).**
   - [`home-mixer/params/param.rs#L878-L883`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L878-L883) adds a new boolean feature switch, `RescoreCachedPostsAfterDontLike` (`rust_home_mixer_rescore_cached_posts_after_dont_like`), defaulting to `false`.
   - [`home-mixer/query_hydrators/dont_like_rescore_query_hydrator.rs#L1-L62`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/query_hydrators/dont_like_rescore_query_hydrator.rs#L1-L62) adds `DontLikeRescoreQueryHydrator`, wired into `PhoenixCandidatePipeline::dependent_query_hydrators` at [`home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs#L623-L626`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs#L623-L626) and [`#L1227-L1229`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs#L1227-L1229).
   - Using the new helper `latest_dont_liked_impression_ms` in [`home-mixer/util/viewer_history.rs#L142-L176`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/util/viewer_history.rs#L142-L176), when `query.reuses_cached_scores()` and `RescoreCachedPostsAfterDontLike` are both true, it checks whether the viewer's most recent `ClientTweetNotInterestedIn` action on `HomeTimelineRanking` happened after the cached posts' latest `last_scored_at_ms`. If so, it sets `rescore_cached_posts = true`, clears `cached_critic_blob`, and clears `weighted_score` on every cached post so they are rescored instead of reusing stale cached scores.

3. **Author engagement-count cache TTLs tripled from 60 seconds to 180 seconds, with a tighter Redis timeout.**
   - [`home-mixer/candidate_hydrators/author_engagement_counts_hydrator.rs#L27-L30`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/candidate_hydrators/author_engagement_counts_hydrator.rs#L27-L30) raises the Moka cache `ttl` from `Duration::from_secs(60)` to `Duration::from_secs(180)`.
   - [`home-mixer/candidate_hydrators/immersive_author_engagement_counts_hydrator.rs#L18`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/candidate_hydrators/immersive_author_engagement_counts_hydrator.rs#L18) raises `CACHE_TTL` from `Duration::from_secs(60)` to `Duration::from_secs(180)`.
   - [`home-mixer/clients/author_engagement_counts_client.rs#L16`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/clients/author_engagement_counts_client.rs#L16) lowers `MGET_NODE_TIMEOUT` from `150ms` to `80ms`.

4. **Weights files re-synced with no numeric weight changes.**
   Both [`home-mixer/params/param.rs`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs) and [`vm-ranker/params.rs`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/vm-ranker/params.rs) updated their feature-switch sync timestamp comment to `2026-12-23T16:00:33Z`, and `home-mixer/params/param.rs` added two shadow-traffic entries (`Experiment24Fou`, `Experiment7Fou`) at [`#L126-L132`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/home-mixer/params/param.rs#L126-L132) plus `RescoreCachedPostsAfterDontLike` above. No numeric weight value changed; the README weights table and `latest.json` links are refreshed to commit `303c941a`.

## Why it matters for ranking (interpretation)

- **Wider reach for the dedicated reply-spam model (live now):** Lowering `GEMMA_REPLY_SPAM_MIN_FOLLOWERS` from `100_000` to `75_000` puts replies under mid-to-large accounts (75k–100k followers) through the specialized `oai-gemma4-26b-reply-spam` classifier instead of the general reply scorer. The repo does not publish the model weights or exact score differences between the two models, so we cannot measure how much stricter the dedicated model is, only that more mid-sized creator threads now get the stricter spam-focused path.
- **Faster feedback loop after "Not interested" (watch item, off by default):** Today, cached For You candidates can reuse previously computed scores even right after a viewer taps "Not interested" on a similar post. If X flips `RescoreCachedPostsAfterDontLike` on in production, a single "Not interested" tap on Home will force cached candidates to be rescored with that new negative event in the viewer's history—meaning negative feedback would suppress similar or same-topic queued posts faster within the same session.
- **Slightly staler author engagement-count features (minor, live now):** Extending the per-author engagement-count cache from 1 minute to 3 minutes reduces Redis load, at the cost of a slightly slower refresh (up to 3 minutes) when an author's recent engagement counts spike. For most accounts this is unlikely to be noticeable.

## What to do differently

- **If you grow by replying under 75k–100k accounts:** Treat those threads with the same care as 100k+ accounts. Avoid low-effort, generic, or promotional replies that look like reply spam; lead with concrete, on-topic substance.
- **Nothing new yet for "Not interested" rescoring**, since the flag defaults to `false`, though it reinforces the existing rule: avoid posting off-topic or bait content that triggers "Not interested" taps (already weighted heavily at `-61.8`).
- **Nothing to change** for the 180-second cache TTL or the weights-table link refresh.

## Confidence

**High** for the facts: every threshold, default flag value, and cache TTL is a literal constant in the diff. **Medium** for the practical impact of the 75k reply-spam threshold, because the weights and calibration of `oai-gemma4-26b-reply-spam` vs. `oai-gemma4-26b-2` are not in the repository, and `RescoreCachedPostsAfterDontLike` is off by default so we cannot see whether it is enabled in production experiments.
