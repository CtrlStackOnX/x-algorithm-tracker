---
title: "Baseline: how For You ranking works as of commit f8902ae4"
summary: "Starting point: For You scores each post as a weighted sum of predicted actions, where sends, replies, quotes and follows count far more than likes; posts older than 48 hours are dropped, and a cold-start rule can lift a small account's fresh original post."
date: 2026-12-03
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/commit/f8902ae4badffed982cf2fabc7fbbf27123c8a96
  - https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/README.md
upstream_ref: f8902ae4badffed982cf2fabc7fbbf27123c8a96
compared_to: none (first entry)
confidence: medium
---

# Baseline: how For You ranking works as of commit f8902ae4

This is the starting point for the tracker. It reads the upstream code at commit
[`f8902ae4`](https://github.com/xai-org/x-algorithm/commit/f8902ae4badffed982cf2fabc7fbbf27123c8a96)
(committed 2026-12-03 06:41 UTC) and summarizes what the code shows about how the For You feed is
built. Future entries will say what changed relative to this.

Thanks to the X team for publishing this. Reading the real weights and filters beats guessing.

All links below are pinned to that commit. Anything marked **Interpretation** is my reading, not something the code states.

## What changed

Nothing yet. This entry records the starting state.

### 1. The pipeline in one paragraph

A For You request runs a "Post Pipeline", then a "Blending Pipeline" that adds ads and other items.
Per the upstream
[README](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/README.md#overview):
"Posts come from two places: In-Network ... Out-of-Network ... Both are ranked together by the same
model." The stage order is visible in code:
[`phoenix_candidate_pipeline.rs`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs#L407-L560)
builds sources, then filters, then scorers (`PhoenixScorer`, `ImmersiveVideoScorer`, `VMRanker`,
`PageDecodeRerankScorer`, `PageRlExplorationScorer`), then `TopKScoreSelector`, then post-selection
filters (`VFFilter`, `AncillaryVFFilter`, `AncestorVideoFilter`, `DedupConversationFilter`,
`VideoCarouselFilter`).

Selection sizes, from [`home-mixer/params/config.rs`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/config.rs#L19-L20):

```rust
pub const TOP_K_CANDIDATES_TO_SELECT: usize = 50;
pub const RESULT_SIZE: usize = 35;
```

### 2. Candidate sources: in-network vs out-of-network

Source list ([`phoenix_candidate_pipeline.rs` L407-L418](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs#L407-L418)):

```rust
thunder_source, popular_posts_source, tweet_mixer_source, simclusters_source,
phoenix_source, phoenix_topics_source, phoenix_moe_source, popular_video_source,
sid_source, cached_posts_source,
```

- **In-network:** `ThunderSource` asks Thunder for recent posts from accounts the viewer follows.
  Default cap: `ThunderMaxResults = 1200`
  ([`param.rs` L30-L34](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L30-L34)).
- **Out-of-network:** Phoenix retrieval (embedding match between the viewer and posts), SimClusters
  (clusters of accounts and posts by who engages with what), and a shared list of popular recent
  posts. The README's component table says Phoenix retrieval "returns the posts nearest the viewer"
  and `popular_posts_source` is "a shared list of popular recent posts, initially from the
  most-followed active accounts."
- **Scoring budget is split fairly across sources.** `FairShareRankingFilter` is on by default and
  keeps at most `PhoenixScoresResultSize = 2800` candidates, shared out in proportion to how many
  each source type supplied
  ([`param.rs` L1783-L1793](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L1783-L1793),
  [`fair_share_ranking_filter.rs`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/filters/fair_share_ranking_filter.rs)).

### 3. What the ranker predicts, and the weights

`PhoenixScorer` asks the Phoenix model for a probability for each action the viewer might take on
each post. The score is then a weighted sum of those predictions
([`xai-value-model/scoring.rs` `weighted_terms`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/xai-value-model/scoring.rs#L122)).
The default mode is `"weighted"`
([`param.rs` L627-L631](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L627-L631)).

How to read the weights, per X's own comment in the code
([`param.rs` L449-L477](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L449-L477)):

> Each weight multiplies the *predicted* probability of that action (P(favorite), P(repost), ...) or
> a continuous value e.g. watch time -- the weights do not multiply raw engagement counts.

So "a report is worth -234" does not mean one report cancels 234 likes. The weight scales the
model's estimate of how likely *this viewer* is to act.

Defaults in
[`home-mixer/params/param.rs` L478-L612](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L478-L612),
highest first. The upstream README says cron scripts set these defaults to the primary production
values.

| Predicted action | Default weight |
| --- | ---: |
| share via copy link (`share_via_copy_link`) | 20.0 |
| reply | 5.0 (plus a +15.0 boost, see below) |
| share via DM (`share_via_dm`) | 5.0 |
| quote | 5.0 |
| follow author (`follow_author`) | 4.0 |
| share | 2.118 |
| repost (`retweet`) | 1.0 |
| like (`favorite`) | 0.708 |
| click then dwell time (`cont_click_dwell_time`, continuous) | 0.385 |
| click | 0.274 |
| open link (`open_link`) | 0.2 |
| photo expand | 0.05 |
| dwell (yes/no) | 0.05 |
| quoted-post click (`quoted_click`) | 0.05 |
| post unexplored (`post_unexplored`, in-network posts only) | 0.015 |
| dwell time (`cont_dwell_time`, continuous) | 0.0075 |
| video open, profile click, video quality view, quoted video view, post video, Grok analyze, completion | 0.0 |
| not dwelled (predicted quick skip) | -0.02 |
| block author | -31.2 |
| not interested | -55.72 |
| mute author | -58.8 |
| report | -234.0 |

Excerpt:

```rust
param!(ReplyWeight, f64, "rust_home_mixer_reply_weight", 5.0);
param!(ShareViaCopyLinkWeight, f64, "rust_home_mixer_share_via_copy_link_weight", 20.0);
param!(FavoriteWeight, f64, "rust_home_mixer_favorite_weight", 0.708);
param!(ReportWeight, f64, "rust_home_mixer_report_weight", -234.0);
```

**How the sum is turned into a score.** The offset step keeps negative totals tiny but ordered
([`scoring.rs` L292](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/xai-value-model/scoring.rs#L292)):

```rust
if combined_score < 0.0 {
    (combined_score + w.offset_negative_sum()) / total_sum * NEGATIVE_SCORES_OFFSET   // 0.001
} else {
    combined_score + NEGATIVE_SCORES_OFFSET
}
```

**Mutual-follow reply boost.** For an original post (not a reply, not a repost) from an author the
viewer follows and who follows the viewer back, the reply weight becomes 5.0 + 15.0 = 20.0
([`inputs.rs` L21-L23](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/xai-value-model/inputs.rs#L21-L23),
[`weights.rs` `reply_weight_for`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/xai-value-model/weights.rs#L130-L138),
`BidirectionalFollowReplyWeightBoost = 15.0` at
[`param.rs` L485-L490](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L485-L490)).
The upstream doc
[`docs/BIDIRECTIONAL_BOOST_CHANGE.md`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/docs/BIDIRECTIONAL_BOOST_CHANGE.md)
says this was tested at values 5, 10, 15 and 20 in July 2026 and set to 15 on July 24, 2026.

**Different defaults in a second copy.** The separate reranking service has its own copy of the
parameters with different defaults for some weights
([`vm-ranker/params.rs`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/vm-ranker/params.rs)):
favorite 0.5 (vs 0.708), click 0.3 (0.274), share 2.0 (2.118), video open 0.07 (0.0),
not interested -47.52 (-55.72), dwell time 0.004 (0.0075), click dwell time 0.4 (0.385),
post unexplored 0.02 (0.015). Reply, repost, DM share, copy-link share, quote, follow, block, mute
and report match. That copy only computes scores if `ComputeValueModel` is true, and its default is
`false` ([`vm-ranker/params.rs` L296](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/vm-ranker/params.rs#L296)).
This tracker uses the `home-mixer` values as the headline numbers.

### 4. Reranking, author repeats, out-of-network discount, diversity

Per the README, scoring is "weighted sum, then repeated-author decay, an out-of-network discount, a
new-author boost," then `VMRanker` calls the reranking service. The defaults for these live in
`vm-ranker/params.rs` and the shared scoring code:

```rust
EnableAuthorDiversity            true      // L212
AuthorDiversityDecay             0.5
AuthorDiversityFloor             0.25
OonWeightFactor                  0.75      // out-of-network posts' score x 0.75
TopicOonWeightFactor             0.5
EnableOonRescoreForInNetworkRepliesRetweets  true
DppEnabled                       true      // diversity reranking over post embeddings
DppTheta                         0.65
```

Author repeat multiplier, from
[`scoring.rs` `diversity_multiplier`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/xai-value-model/scoring.rs#L314):
`(1 - floor) * decay^k + floor`, where `k` is how many higher-scored posts from the same author are
already in the pool. With the defaults above (calculated from the formula): 1st post x1.0,
2nd x0.625, 3rd x0.4375, 4th x0.34375, trending toward x0.25.

For out-of-network posts the multiplier is 0.75 (a new viewer account gets 0.00001 when
`NewUserAgeThresholdSecs` is set, but that threshold defaults to 0).

`VMRanker` then reorders with a determinantal point process over post embeddings, "giving up a
little score for less similarity between neighbours"
([README, Ranking table](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/README.md)).

Also present but **off by default** (`NegativityDemotionEnabled = false`,
[`vm-ranker/params.rs` L400](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/vm-ranker/params.rs#L400)):
a demotion that multiplies an out-of-network post's score by 0.3 when its repost-to-like ratio is
above 0.07 (with at least 50 likes) or its predicted open-link score is more than 1.5x the median of
the top 35 ([`negativity_demotion.rs`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/vm-ranker/scoring/negativity_demotion.rs)).

### 5. Filters

Pre-scoring filters, in order
([`phoenix_candidate_pipeline.rs` L458-L479](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs#L458-L479)):
duplicates, zero-fav codivert (experiment, off by default), missing core data, new-user soft NSFW,
**age**, the viewer's own posts, **out-of-network retweets and replies**, out-of-network NSFW from
SimClusters, repost dedup, ineligible subscriber-only posts, already seen and already served posts,
viewer muted keywords, author social-graph (blocks and mutes), video, topic ids, new-user minimum
engagement, holdouts, and fair share.

Two that matter most for a small account:

- **Age:** `MAX_POST_AGE = 48 * 60 * 60`, applied by `AgeFilter`
  ([`config.rs` L41](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/config.rs#L41)).
  A post older than 48 hours is not a candidate.
- **Out-of-network replies:** `OONRetweetReplyFilter` drops a candidate when it is not from an
  account the viewer follows and is a retweet or a reply, unless `EnablePhoenixOonReplies` is on.
  Its default is `false`
  ([`oon_retweet_reply_filter.rs`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/filters/oon_retweet_reply_filter.rs#L7-L27),
  [`param.rs` L73-L78](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L73-L78)):

```rust
!((c.in_network == Some(false) && (is_retweet || oon_reply_dropped))
    || (is_reply && c.ancestors.is_empty()))
```

Post-selection filters run after the order is fixed: `VFFilter` drops posts that visibility
filtering says to drop, and `DedupConversationFilter` collapses extra branches of one conversation.

**Visibility rules (separate from ranking).** `visibility-filtering/` decides whether a post can be
shown at all. For recommendations from accounts the viewer does not follow, the
`TIMELINE_HOME_RECOMMENDATIONS` list adds author-label drops and post drops
([`levels.rs` L101-L108](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/levels.rs#L101-L108),
[L215-L220](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/levels.rs#L215-L220),
[L342-L383](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/levels.rs#L342-L383)):

```rust
OON_AUTHOR_LABEL_DROPS: spam_high_recall, compromised, read_only, impersonation_high_precision,
                        abusive_high_recall, do_not_amplify   (author labels)
OON_POST_DROPS: DO_NOT_AMPLIFY, MALICIOUS_URL, SPAM_HIGH_RECALL, BRAZIL_ELECTION_LEGAL
```

(The Brazil election rule is listed in this snapshot even though the upstream README says that
filter was removed on October 26, 2026. Not clear from the code alone whether that entry is inert.)

### 6. Boost for new, small accounts ("cold start")

[`author_cold_start.rs`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/scorers/author_cold_start.rs#L240-L246)
can lift one low-exposure post into the viewer's ranking. A post is eligible when:

```rust
c.in_reply_to_tweet_id.is_none()          // not a reply
    && c.retweeted_tweet_id.is_none()     // not a repost
    && author_followers_count <= follower_cap   // ColdStartFollowerCap = 50000
```

and, in `apply_cold_start` ([L337](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/scorers/author_cold_start.rs#L337)):
post age <= `ColdStartMaxPostAgeSecs` (7200 s, 2 hours), home impressions <
`ColdStartImpressionThreshold` (200), and the post's language is one the viewer understands.
The chosen post's score is raised to the score currently at rank index 15 (the 16th-highest), picked
by `rand::rng().random_range(15..16)` from `ColdStartSlotMin = 15` and `ColdStartSlotMax = 16`
([`cold_start_target`, L268](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/scorers/author_cold_start.rs#L268)). Selection among eligible posts uses Thompson sampling over likes per
impression (`ColdStartBetaAlpha0 = 0.75`, `ColdStartBetaBeta0 = 49.25`, top 2 by sample, then best
score). It is on by default (`EnableViewerColdStart = true`,
[`param.rs` L787](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L787)).

### 7. Author, verified status, replies, links, media, freshness

- **Author effects:** the model gets the viewer's recent engagement history as its main input
  (README, step 1), so affinity with an author is learned from the viewer's own behavior. The
  mutual-follow reply boost (section 3) and the follower cap for cold start (section 6) are the
  explicit author-level rules in the ranking path.
- **Verified / Premium:** searching `home-mixer/`, `vm-ranker/`, `xai-value-model/` and
  `phoenix/xrex/models/` for "verified", "premium" and "blue" found no ranking input or weight. The
  only "verified" hits in visibility rules are about phone verification and age verification.
  Subscriber-only posts are filtered by `IneligibleSubscriptionFilter` when the viewer cannot access them.
- **Replies:** the weight on predicted replies is 5.0 (20.0 for mutual-follow originals).
  Replies as feed items are dropped for non-followers by default (section 5). Replies are also
  excluded from the cold-start boost (section 6).
- **Links:** `open_link` is a positive 0.2 and `click` is 0.274. No link penalty exists in the
  weights. The only link-specific rules found are `MALICIOUS_URL` post drops (visibility) and the
  off-by-default negativity demotion in section 4.
- **Media:** `photo_expand` 0.05. Video heads (`video_open`, `vqv`, `completion`, `post_video`) are
  0.0 in the `home-mixer` defaults.
- **Freshness:** a hard 48-hour cutoff (section 5) and the 2-hour cold-start window (section 6).
  No time-decay formula was found in the value-model scoring code. The Phoenix model itself, which
  produces the predictions, is trained code, and its input features (for example post age) were not
  traced for this entry.

### 8. Upstream-announced changes before this baseline

From the upstream README "Notable Updates":
October 26, 2026 (Brazil election filter removed), October 13, 2026 (retrieval trained to surface
posts people read all the way through), October 8, 2026 (ranking predicts time spent better),
September 18, 2026 (Under the Hood adds legal-visibility info), August 14, 2026 (how weights work),
August 13, 2026 (release adds configuration, visibility filtering and Phoenix training code).
See the [README](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/README.md#notable-updates).

## Why it matters for ranking (interpretation)

**Interpretation, not stated in the code:**

- Because the weights multiply predicted probabilities, the biggest levers are actions that are rare
  but heavily weighted: sending a post to someone (copy-link 20, DM 5), replying (5), quoting (5)
  and following the author (4). A like (0.708) counts, but much less per predicted action.
- Negative actions are weighted large because they are rare. Posts that make people mute, block,
  report or tap "not interested" lose a lot, but that prediction is personalized to each viewer, so
  the practical lever is writing for the right audience, not avoiding all disagreement.
- Out-of-network replies being dropped by default suggests replies mostly reach For You through
  people who already follow the replier. A reply is still seen by people reading the thread, which
  this code does not cover.
- The cold-start rule is the only code path aimed at small accounts, and it applies to original
  posts. An account that posts originals regularly has more chances to be sampled than one that
  only replies.
- The repeat-author multiplier suggests one strong original per day competes better than several
  posts in a row, if that setting is live in production.

## What to do differently

For a small account that grows mostly through replies plus about one post a day:

1. Keep the daily original post. It is the item that can be lifted by the cold-start rule, which
   needs: an original post, 50,000 followers or fewer, under 200 impressions, under 2 hours old.
2. Write posts people will send to someone: a clear takeaway, a table, a recipe, a benchmark. Sends
   by copy-link (20) and DM (5) outweigh likes (0.708).
3. Ask a real question or leave a specific open thread in the main post. Reply prediction is
   weighted 5, and 20 for mutual follows. Then answer replies, and follow back people you want to
   build mutuals with.
4. Keep replying in other people's threads, but expect the payoff to be the people who follow you
   and the readers of that thread, not For You to strangers.
5. Post when your audience is awake: posts older than 2 hours lose the cold-start window, and
   after 48 hours they are out entirely.
6. Don't post several originals back to back. The repeat-author multiplier is x0.625 for the 2nd
   post in a request, if enabled.

## Confidence

**Medium.**

- **High** that the constants above are what the code at this commit contains (each has a pinned link).
- **Medium** that they match production. The upstream README says cron jobs set `home-mixer`
  defaults to production values, but experiments run on small shares of traffic, and some values
  in `vm-ranker/params.rs` differ from `home-mixer`.
- **Low** on anything about the Phoenix model's learned behavior, post-age features, and whether
  the author-repeat and out-of-network multipliers are live. Whether the
  author buckets for cold start are all-on in production is also unclear (the code has
  experiment arms that default to everyone being eligible).
- The visibility-filtering rule lists and the Phoenix training code are large. This entry covers the
  ranking path and the rules most relevant to recommendations, not every rule.
