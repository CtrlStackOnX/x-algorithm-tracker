# Glossary

Plain-words definitions of the terms used in this tracker's entries, README and methodology.
Where it helps, each term points to where it shows up in the upstream code.
Code links are pinned to upstream commit [`e7afa63d`](https://github.com/xai-org/x-algorithm/commit/e7afa63da5c74739873b29ba8eda293a731f5d78), so line numbers can differ in later commits.

These definitions describe the published code.
They are not official X definitions, and the [known limits](METHODOLOGY.md#known-limits) apply here too.

## Ranking terms

### Candidate, candidate sourcing

A *candidate* is a post that might be shown in someone's feed.
*Candidate sourcing* is the first step of building a feed: gathering a pool of possible posts from several sources before any ranking happens.
Each source has its own file in [`home-mixer/sources/`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/sources).
Some sources fetch posts from accounts the viewer follows, and others find posts from accounts they don't (see [in-network and out-of-network](#in-network-out-of-network)).

### Cold start

A rule that can lift one fresh original post from a small account into a viewer's ranking.
The [baseline entry](entries/2026-12-03-repo-baseline.md) lists its conditions: an original post, 50,000 followers or fewer, under 200 home impressions, and under 2 hours old.
It is in [`home-mixer/scorers/author_cold_start.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/scorers/author_cold_start.rs).

### Dwell, dwell time, not dwelled

*Dwell* is whether a viewer stops on a post instead of scrolling past it, a yes-or-no prediction.
*Dwell time* is a predicted amount of time spent on the post, a continuous value rather than a yes or no.
*Not dwelled* is the prediction that the viewer will skip the post quickly, and it has a small negative weight.
In the weights they appear as `DwellWeight`, `ContDwellTimeWeight` and `NotDwelledWeight` (see the [weights table](README.md#current-key-weights)).

### Filters

Rules that remove candidates.
Some run before scoring, such as the 48-hour age cutoff (`MAX_POST_AGE` in [`home-mixer/params/config.rs` L41](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/config.rs#L41)) or the rule that drops out-of-network replies and reposts ([`oon_retweet_reply_filter.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/filters/oon_retweet_reply_filter.rs)).
Others run after the order is fixed.
They live in [`home-mixer/filters/`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/filters).
A filtered post is not ranked lower; it is not shown at all.
See also [visibility filtering](#visibility-filtering).

### For You

The recommended timeline on X: the feed of posts picked for each viewer, including posts from accounts they don't follow.
It is the feed the upstream repository's code builds, and the only feed this tracker covers.

### Head, engagement head

A *head* is one output of the ranking model: the prediction for one kind of action, such as a reply, a like or a share.
Each head predicts one kind of action, and each head's prediction gets its own [weight](#weight).
An *engagement head* is a head for an engagement action.
The 2026-12-04 entry covers the switch `ExcludeIneligibleEngagementHeads` ([`vm-ranker/params.rs` L339-L344](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L339-L344)), which leaves some heads out of a post's score when the post carries certain [labels](#label-safety-label).

### home-mixer and vm-ranker

Two parts of the upstream code that both define the ranking [weights](#weight).
`home-mixer` assembles the For You feed: it gathers candidates, filters them, scores them and picks the final list.
Its defaults are in [`home-mixer/params/param.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs).
`vm-ranker` is a separate ranking service with its own copy of the weights, in [`vm-ranker/params.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs).
Some of the two copies' values differ, and which copy serves live traffic is not known.
The tracker shows both (see [the decision record](docs/decisions/0004-track-both-weight-copies.md)).

### In-network, out-of-network

*In-network* posts come from accounts the viewer follows.
*Out-of-network* posts, often shortened to *OON*, come from accounts they don't follow.
In the code, each candidate carries an `in_network` flag.
Out-of-network posts are treated differently in places.
Their score is multiplied by a factor (`OonWeightFactor`, 0.75 by default in [`vm-ranker/params.rs` L253-L258](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L253-L258)), and out-of-network replies are dropped unless `EnablePhoenixOonReplies` is on ([`param.rs` L73-L78](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L73-L78), default off).

### Label, safety label

A tag that X attaches to a post or an account, such as `PROMOTES_REPLIES` or `MALICIOUS_URL`.
The code reads labels and acts on them, for example by dropping a post or by leaving engagement heads out of its score ([`vm_ranker_engagement_labels.rs` L16-L23](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/scorers/vm_ranker_engagement_labels.rs#L16-L23)).
The code does not show how or when labels are assigned; that happens outside the repository.

### Mutual follow

Two accounts that follow each other.
The code calls it a *bidirectional follow*.
For an original post (not a reply or a repost) from a mutual follow, the reply weight gets an extra boost: `BidirectionalFollowReplyWeightBoost` is added to the reply weight in [`xai-value-model/weights.rs` L130-L137](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/xai-value-model/weights.rs#L130-L137), and eligibility is checked in [`xai-value-model/inputs.rs` L21-L23](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/xai-value-model/inputs.rs#L21-L23).
The upstream note [`docs/BIDIRECTIONAL_BOOST_CHANGE.md`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/docs/BIDIRECTIONAL_BOOST_CHANGE.md) explains how its value was chosen.

### Phoenix

The name of X's machine-learning models in the upstream code.
*Phoenix retrieval* finds out-of-network posts that match a viewer.
The Phoenix ranking model predicts how likely the viewer is to take each action on each post.
The model code is in [`phoenix/`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/phoenix).

### Predicted engagement

The model's estimate of how likely this viewer is to take an action on this post, such as liking, replying or reporting it.
It is a probability for yes-or-no actions, or a predicted value such as dwell time.
Ranking works on these predictions, not on the post's actual like or reply counts.

### Repeat-author decay (author diversity)

A multiplier that lowers the score of each additional post from the same author in one feed request, so one account does not fill the feed.
The formula is `diversity_multiplier` in [`xai-value-model/scoring.rs` L314](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/xai-value-model/scoring.rs#L314).

### Score, weighted sum, value model

A post's *score* is how the ranker orders it.
Each [predicted engagement](#predicted-engagement) is multiplied by its [weight](#weight), and the results are added up into a *weighted sum*.
Further steps then adjust that sum, such as the out-of-network factor and [repeat-author decay](#repeat-author-decay-author-diversity).
The code that does the arithmetic is the *value model*, starting at `weighted_terms` in [`xai-value-model/scoring.rs` L122](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/xai-value-model/scoring.rs#L122).

### Thunder, SimClusters

Two [candidate sources](#candidate-candidate-sourcing).
*Thunder* supplies recent posts from accounts the viewer follows ([`thunder_source.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/sources/thunder_source.rs)).
*SimClusters* groups accounts and posts by who engages with what, and is one of the out-of-network sources ([`simclusters_source.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/sources/simclusters_source.rs)).

### Visibility filtering

A separate set of rules, in [`visibility-filtering/`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/visibility-filtering), that decides whether a post may be shown at all, for example because of spam, safety or legal labels.
It is separate from ranking: a post that visibility filtering drops is not shown, whatever its score.
The rule lists by surface are in [`visibility-filtering/rules/levels.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/visibility-filtering/rules/levels.rs).

### Weight

A number that says how much one predicted action counts toward a post's score.
Positive actions such as a reply or a share have positive weights, and negative actions such as a block or a report have negative ones.
A weight multiplies the *predicted probability* of the action, not a count of real actions, so "a report is weighted -234" does not mean one report cancels 234 likes.
The current values are in the [weights table](README.md#current-key-weights).

## Configuration terms

### Param, feature switch, default

Many tunable values in the upstream code are declared as *params* with the `param!` macro.
Each one has a name, a type, a configuration key such as `"rust_home_mixer_reply_weight"`, and a default value.
The configuration system that reads these keys is called *feature switches* in the code (`use xai_feature_switches::param;` at the top of [`param.rs`](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs)).
The value written in the code is only the *default*: the live configuration can override it.
Upstream says it syncs the defaults in `param.rs` to the primary production values, and the file's first line records the time of its last sync ([L1](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L1)).

### Experiment

A test of a change on a share of traffic.
Upstream says it aims to make experiments that run on a notable share of traffic, such as 10% or more, visible in the repository ([README L430-L432](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/README.md#L430-L432)).
Smaller experiments may not appear.

### Shadow traffic, shadow test

A way of trying a change without affecting what people see.
In general, the change runs alongside real requests, and its results are recorded but not served.
Entries list shadow-only changes briefly as having no effect on what is served.
The 2026-12-04 entry has an example.

## Tracker terms

### Upstream, upstream commit

*Upstream* is X's repository [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm), which this tracker reads.
An *upstream commit* is one published change to it, identified by its SHA.

### Commit SHA, pinned link

A *commit SHA* is the 40-character ID of one exact version of the code, often shortened to its first 8 characters, such as `e7afa63d`.
A *pinned link* points to a file and line range at one SHA instead of the moving `main` branch, so it keeps pointing at the same lines.
See [how claims are pinned](METHODOLOGY.md#how-claims-are-pinned-to-code).

### Compare range

Two commits side by side, written `older...newer`.
GitHub's compare view for the range shows every line that changed between them.
Each repository entry links one, using its `compared_to` and `upstream_ref` commits.

### Ranking-relevant

A change that can alter which posts are shown, in what order, or to whom.
Only ranking-relevant changes get an entry.
See [what counts](METHODOLOGY.md#what-counts-as-a-ranking-relevant-change).

### Facts, interpretation, confidence

Entries keep what the code says (*facts*) apart from what the tracker thinks it means (*interpretation*) and what to do about it (*recommendations*).
Each entry also gives a *confidence* level, high, medium or low, for how well the evidence supports the interpretation.
See [METHODOLOGY.md](METHODOLOGY.md#facts-guesses-and-recommendations).

### Rollup

A monthly entry that sums up the previous month's entries.
It adds no new facts; every claim links to the entry it came from.
See [monthly rollups](METHODOLOGY.md#monthly-rollups).
