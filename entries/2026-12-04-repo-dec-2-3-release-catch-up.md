---
title: "Dec 2-3 release catch-up: replying back is exempt from reply-spam labels, and the engagement-bait path was wired up a day before it was switched on"
summary: "Two upstream commits (Dec 2 and Dec 3) that the baseline snapshot did not diff: replies to someone who replied to you now skip the automatic reply-spam labels, the engagement-bait labels reach the ranker for the top 200 posts, 'not interested' got heavier, the new-post boost only goes to viewers who read the post's language, and a follower's mute now blocks that author's notifications."
date: 2026-12-04
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/52d45989090e63992ba04e4f6cfccd73bf8cc05c...f8902ae4badffed982cf2fabc7fbbf27123c8a96
  - https://github.com/xai-org/x-algorithm/commit/134239ebb5283c0bc824e76800ceb1e2a0a092ec
  - https://github.com/xai-org/x-algorithm/commit/f8902ae4badffed982cf2fabc7fbbf27123c8a96
  - https://x.com/ThePeterMick/status/2128420161044541882
upstream_ref: f8902ae4badffed982cf2fabc7fbbf27123c8a96
compared_to: 52d45989090e63992ba04e4f6cfccd73bf8cc05c
confidence: medium
---

# Dec 2-3 release catch-up: replying back is exempt from reply-spam labels, and the engagement-bait path was wired up a day before it was switched on

The [baseline entry](2026-12-03-repo-baseline.md) describes the code at
[`f8902ae4`](https://github.com/xai-org/x-algorithm/commit/f8902ae4badffed982cf2fabc7fbbf27123c8a96)
as a snapshot, but it did not diff the two upstream commits before it.
This entry does that.
It compares
[`52d45989`](https://github.com/xai-org/x-algorithm/commit/52d45989090e63992ba04e4f6cfccd73bf8cc05c)
(2026-11-25) with `f8902ae4`
([compare, 211 files, +15,243 / -2,506 lines](https://github.com/xai-org/x-algorithm/compare/52d45989090e63992ba04e4f6cfccd73bf8cc05c...f8902ae4badffed982cf2fabc7fbbf27123c8a96)),
across
[`134239eb`](https://github.com/xai-org/x-algorithm/commit/134239ebb5283c0bc824e76800ceb1e2a0a092ec)
(2026-12-02 09:00 UTC) and `f8902ae4` (2026-12-03 06:41 UTC).
Most of the diff is serving infrastructure, model code and tests, and is skipped.
Everything below was re-checked against the code.

First spotted by [@ThePeterMick](https://x.com/ThePeterMick/status/2128420161044541882), who read the same release.
Every claim here stands on the linked code alone.

All links are pinned to `f8902ae4`.
Two weight copies exist: `home-mixer/params/param.rs` (the headline numbers in the README table) and `vm-ranker/params.rs`.
Each number below says which copy it comes from.

## What changed

### 1. Replying back is exempt from the automatic reply-spam labels (f8902ae4)

The abuse-enforcement rules for posts add a 30-day label when a classifier score says so
([`enforcement_post.yaml` L39-L58](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/abuse-enforcement-service/service-lib/rules/enforcement_post.yaml#L39-L58)):

```yaml
- id: act_add_llm_slop_post_label        # labels: ["RiskyHighVizReply"]
- id: act_add_gibberish_post_label       # labels: ["SpamHighRecall"]
- id: act_add_fast_reply_spam_post_label # labels: ["SpamHighRecall"]
      ttl_msec: 2592000000               # 30 days
```

After a rule decides to act, a final check can turn the action into a skip
([`rules.rs` L296-L313](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/abuse-enforcement-service/service-lib/src/rules.rs#L296-L313)):
`Ok((Decision::Act(_), _)) => match invited_reply_stop(facts)`.
The skip is called `invited_reply`
([`safety_checks.rs` L188-L192](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/abuse-enforcement-service/service-lib/src/safety_checks.rs#L188-L192)):
"the reply's parent post mentions the reply's author in its own text, or is someone else's reply to the reply's author".

The second half is new in this release.
Before, the check only skipped a reply when the parent post typed the replier's @ name
(that part dates from [`e005f95`](https://github.com/xai-org/x-algorithm/commit/e005f9528e504596f2c024a274d5fb533ce6488a), 2026-11-24).
Now it also skips when the parent is someone else's reply to the replier
([`invited_reply.rs` L46-L55](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/abuse-enforcement-service/service-lib/src/invited_reply.rs#L46-L55)):

```rust
if self.typed_mentions.contains(&replier) {
    InvitedReply::Mentioned
} else if self.in_reply_to_user == Some(replier) && self.author != Some(replier) {
    InvitedReply::RepliedTo
```

The test that used to say the opposite was rewritten in the same diff:
`a_parent_that_only_replies_to_the_replier_does_not_invite` (expected `NotInvited`) became
`someone_elses_reply_to_the_replier_invites` (expected `RepliedTo`), and a new test,
`the_repliers_own_reply_to_themselves_does_not_invite`, says replying to your own reply does not count.

Limits visible in the code:

- Accounts above a follower ceiling, or a credibility score, are skipped before any of this
  ([`enforcement_post.yaml` L23-L37](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/abuse-enforcement-service/service-lib/rules/enforcement_post.yaml#L23-L37)).
  The published thresholds are marked as mock values ("Prod uses a different follower count threshold; this is a mock value to reduce gaming"), so the real cutoff is not public.
- The invited-reply skip applies to every "act" decision for a post, not only the three labels above.
- What makes the classifier emit `fast_reply_spam_post`, `llm_slop_post` or `gibberish_post` is not in this repository.
  Only the rule that turns the score into a label is.

### 2. The engagement-bait path before the Dec 4 switch (134239eb and f8902ae4)

The [2026-12-04 entry](2026-12-04-repo-engagement-bait-heads-excluded.md) covers the last switch.
These are the pieces that were put in place first:

- **One label now brings two.**
  When the classifier's policy is "promotes replies", the sink now also writes the "promotes clicks" label
  (added in `134239eb`,
  [`task_write_safety_post_annotations_result_sink.py` L263-L281](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/grox/flows/ptos/task_write_safety_post_annotations_result_sink.py#L263-L281)).
  A post labeled for pushing replies therefore also loses its predicted clicks once the exclusion switch is on.
- **Labels are written at any account size.**
  The three `PROMOTES_*` labels have no `is_high_page_rank_user` condition.
  So do `SpamEngagementBaiting`, `SpamEngagementFarming`, `SpamCardManipulation` and `SpamPromotesShares`, which also add the broader `SpamHighRecall` label
  ([`...result_sink.py` L236-L262](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/grox/flows/ptos/task_write_safety_post_annotations_result_sink.py#L236-L262)).
  Only the "else" branch for other spam policies is skipped for high-rank accounts.
- **The home-mixer now sends the flags by default.**
  `VMRankerSendEngagementIneligible` went from `false` to `true` in `134239eb`
  ([`param.rs` L700-L705](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L700-L705)).
- **Labels are looked up for the top 200 candidates by weighted score.**
  `EngagementLabelsMaxCandidates` is 200 (set on 2026-11-19, unchanged)
  ([`param.rs` L712-L717](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L712-L717)),
  and it is used to pick the highest-scored candidates
  ([`vm_ranker.rs` L119-L136](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/scorers/vm_ranker.rs#L119-L136)).
- **Each label now has a plain description** in `f8902ae4`
  ([`underTheHoodLabels.strato` L105-L119](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/under-the-hood/strato/lib/underTheHoodLabels.strato#L105-L119)):
  for `PROMOTES_REPLIES`, "Predicted replies are not counted when ranking this post in the Home timeline."
  The `PROMOTES_CLICKS` text adds "and time spent viewing it after clicking".

One more fact, unchanged but relevant.
A tweet with the `SpamHighRecall` label is dropped for every non-author
in the out-of-network recommendation pass
([`tweet_rules.rs` L956-L961](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/tweet_rules.rs#L956-L961),
[`levels.rs` L215-L220](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/levels.rs#L215-L220) and
[L382](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/levels.rs#L378-L383)).
The home-mixer sends out-of-network candidates to that pass
([`vf_candidate_hydrator.rs` L99-L106](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/candidate_hydrators/vf_candidate_hydrator.rs#L99-L106)).
The in-network pass (`TIMELINE_HOME`) does not list it.

### 3. "Not interested" costs more (134239eb)

`NotInterestedWeight` in the home-mixer copy went from -53.07 to -55.72
([`param.rs` L589-L594](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L589-L594)).
The vm-ranker copy is still -47.52, unchanged since 2026-09-29
([`vm-ranker/params.rs` L126-L131](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/vm-ranker/params.rs#L126-L131)).
Against the home-mixer like weight of 0.708, -55.72 is about 78.7 likes.

### 4. The new-post boost only goes to viewers who read the post's language (f8902ae4)

Inside the cold-start rule for accounts at or under `ColdStartFollowerCap` (50,000 followers;
[`param.rs` L766-L771](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L766-L771)),
an eligible post must now also pass
([`author_cold_start.rs` L355-L363](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/scorers/author_cold_start.rs#L355-L363)):

```rust
&& params.viewer_languages.as_ref()
    .is_none_or(|viewer| readable_by_viewer(viewer, c))
```

The viewer's languages come from a new query hydrator that asks for the languages the viewer understands
([`understood_languages_query_hydrator.rs` L15-L35](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/query_hydrators/understood_languages_query_hydrator.rs#L15-L35)).
Two details in
[`readable_by_viewer`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/scorers/author_cold_start.rs#L122-L131) and
[`viewer_languages`](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/scorers/author_cold_start.rs#L83-L100):

- A post with **no** language code is treated as readable (`is_none_or`).
- A post whose language code is a textless tag such as `und` or `art-x-emoji` is compared with the viewer's list like any other code, so it only passes if the viewer's list contains it.
  The viewer is not gated at all when none of their languages is a real language.

### 5. A follower's mute now blocks that author's notifications (134239eb)

The notification rule list used a rule that only dropped a muted author's post when the viewer did **not** follow the author.
It was replaced with `VIEWER_MUTES_AUTHOR_DROP`, whose audience is everyone
([`levels.rs` L117-L122](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/levels.rs#L117-L122),
[`author_rules.rs` L49-L54](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/visibility-filtering/rules/author_rules.rs#L49-L54)).
The notification golden test changed the follower case from `allow()` to `dropped(... "viewer_mutes_author/drop")`.

### 6. Also added, off by default (134239eb)

- Content dedup in the vm-ranker, `ContentDedupEnabled = false`
  ([`vm-ranker/params.rs` L345-L350](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/vm-ranker/params.rs#L345-L350)).
  It keeps only the best-scored copy when several candidates share the same post, media or media hash.
- A video-completion head, `CompletionWeight = 0.0` and `CompletionMinVideoDurationMs = 30_000`
  ([`param.rs` L570-L575](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L570-L575),
  [L877-L882](https://github.com/xai-org/x-algorithm/blob/f8902ae4badffed982cf2fabc7fbbf27123c8a96/home-mixer/params/param.rs#L877-L882)).
- The negativity demotion is already described in the baseline (it was added in `134239eb`, off by default).

## Why it matters for ranking (interpretation)

- **Item 1 is good news for anyone who answers replies.**
  A back-and-forth under your own post, or under a thread where someone replied to you, should no longer pick up the automatic 30-day reply labels.
  It does not make fast, copy-pasted or AI-sounding replies to strangers safe: those are still judged by classifiers whose inputs the repo does not show.
- **Item 2 shows the engagement-bait labels reaching the ranker a day before the switch that uses them.**
  Reading the two entries together, a post carrying a `PROMOTES_*` label on Dec 4 loses the matching predicted signals.
  The bigger consequence may be the other label: posts judged as engagement baiting or promoting shares also get `SpamHighRecall`, which removes them from strangers' For You candidates.
  Whether a post gets either label depends on a Grok classification whose definitions are not in this repository.
- **Item 3 is a small, steady push toward posts that fit their audience.**
  Which copy of the weight drives the live feed is not visible, and the two copies still disagree.
- **Item 4 mostly matters for posts that cannot be read as text.**
  Whether an emoji-only or image-only post is tagged `und` (stricter) or has no language code (passes) depends on how language is detected, which this repo does not show.
- **Item 5 only affects notifications**, not the feed, and only for people who muted the author.

## What to do differently

- Keep replying to people who reply to you.
  That is the case the exemption was written for.
- Write posts so that the language is clear in text.
  An image with no caption is a small risk for the new-post boost.
- Do not ask for replies, shares or clicks in so many words.
  Item 2 means a flagged post can lose more than the signal it asked for.
- Nothing else changes for most small accounts.

## Confidence

**Medium.**

- **High** that every constant, default and code path above is what the pinned commit contains, and that the dates match the commits.
- **Medium** that the published defaults match production, as with every entry.
- **Low** on what triggers the classifier labels (`fast_reply_spam_post`, `llm_slop_post`, `gibberish_post`, and the PTOS spam policies), and on how language is detected for a post. Neither is in this repository.
