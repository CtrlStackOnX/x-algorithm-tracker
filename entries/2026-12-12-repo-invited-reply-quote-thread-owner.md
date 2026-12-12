---
title: "Replying under a quote of your post, or in a thread you started, now also skips the reply-spam labels (Dec 5 release catch-up)"
summary: "Since upstream commit e19d150d (Dec 5), the invited-reply skip in the abuse-enforcement rules also covers a reply to a post that quotes you and a reply in a conversation you started, and it now applies to account-level decisions triggered by replies too. The 2026-12-05 entry did not cover this part of that commit."
date: 2026-12-12
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/e7afa63da5c74739873b29ba8eda293a731f5d78...e19d150d054046b0df526ebd21ac50d818167626
  - https://github.com/xai-org/x-algorithm/commit/e19d150d054046b0df526ebd21ac50d818167626
upstream_ref: e19d150d054046b0df526ebd21ac50d818167626
compared_to: e7afa63da5c74739873b29ba8eda293a731f5d78
confidence: medium
---

# Replying under a quote of your post, or in a thread you started, now also skips the reply-spam labels (Dec 5 release catch-up)

Upstream commit [`e19d150d`](https://github.com/xai-org/x-algorithm/commit/e19d150d054046b0df526ebd21ac50d818167626) (committed 2026-12-05 18:50 UTC), compared with
[`e7afa63d`](https://github.com/xai-org/x-algorithm/compare/e7afa63da5c74739873b29ba8eda293a731f5d78...e19d150d054046b0df526ebd21ac50d818167626).
The [2026-12-05 entry](2026-12-05-repo-vm-ranker-scores-with-new-weights.md) covered the vm-ranker scoring changes in this commit and treated the abuse-enforcement changes as tests and plumbing.
One of those changes widens the invited-reply skip that the [2026-12-04 catch-up entry](2026-12-04-repo-dec-2-3-release-catch-up.md#1-replying-back-is-exempt-from-the-automatic-reply-spam-labels-f8902ae4) described, so it is written up here.
The code is unchanged at the current upstream head (`0045f531`).

First spotted by @ThePeterMick: https://x.com/ThePeterMick/status/2131669636710101450

## What changed

### 1. Two new reasons a reply counts as invited

A new crate, `abuse-enforcement-service/invited-core`, holds the check.
The reasons a reply counts as invited are now four
([`invited-core/src/lib.rs` L45-L50](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/lib.rs#L45-L50)):

```rust
pub enum InvitedReason {
    TypedMention,
    RepliedTo,
    Quoted,
    ThreadOwner,
}
```

They are checked in this order, after a rule that a reply to your own post never counts
([`lib.rs` L138-L153](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/lib.rs#L138-L153)):

```rust
if parent.author_id == Some(replier_id) {
    return InvitedVerdict::NotInvited;
}
...
if parent.quoted_user_id == Some(replier_id) {
    return InvitedVerdict::Invited(InvitedReason::Quoted);
}
if parent.root_author_id == Some(replier_id) {
    return InvitedVerdict::Invited(InvitedReason::ThreadOwner);
}
```

- **Quoted (new):** the post being replied to quotes a post by the replier.
  The quoted author is read from the parent's `quotedTweet` field
  ([`invited-core/src/tweet_v3_json.rs` L47-L53](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/tweet_v3_json.rs#L47-L53)).
- **ThreadOwner (new):** the replier is the author of the conversation the reply sits in.
  The conversation author is read from the parent post's `conversationControl` data, as `conversationTweetAuthorId`
  ([`tweet_v3_json.rs` L55-L58](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/tweet_v3_json.rs#L55-L58),
  [L121-L138](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/tweet_v3_json.rs#L121-L138)).
  The unit test feeds that field under the `community`, `byInvitation`, `followers` and `premium` variants
  ([L216-L227](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/tweet_v3_json.rs#L216-L227)).

### 2. The skip now acts on the new reasons

Before, the stop only fired for a typed mention or a reply-to
([`safety_checks.rs` L221-L230 at e7afa63d](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/abuse-enforcement-service/service-lib/src/safety_checks.rs#L221-L230)):

```rust
InvitedReply::Mentioned | InvitedReply::RepliedTo => Some(&INVITED_REPLY),
```

Now ([`safety_checks.rs` L246-L259](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/service-lib/src/safety_checks.rs#L246-L259)):

```rust
let verdict = match &facts.entity {
    EntityFacts::Post(post) => post.invited,
    EntityFacts::User(user) => user.invited_evidence.verdict,
};
match verdict {
    InvitedReply::Mentioned
    | InvitedReply::RepliedTo
    | InvitedReply::Quoted
    | InvitedReply::ThreadOwner => Some(&INVITED_REPLY),
    InvitedReply::Unknown => Some(&INVITED_REPLY_UNKNOWN),
    ...
```

The rule engine turns an "act" decision into a skip when this stop fires, as described in the 2026-12-04 entry.

### 3. Account-level decisions are covered too

Before, the stop returned nothing for anything but a post (`let EntityFacts::Post(post) = &facts.entity else { return None; }`).
Now account (`User`) decisions carry `invited_evidence`
([`facts.rs` L97-L101](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/service-lib/src/facts.rs#L97-L101)),
built by `verify_user_evidence`, which runs the same check on the parent of each evidence reply
([`invited_reply.rs` L144-L200](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/service-lib/src/invited_reply.rs#L144-L200)).
The new summary for that check reads "Skips reply-triggered account decisions when an evidence reply was invited or cannot be verified"
([`safety_checks.rs` L165-L187](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/service-lib/src/safety_checks.rs#L165-L187)).

The description string on `INVITED_REPLY` still lists only the older two reasons
([L219-L223](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/service-lib/src/safety_checks.rs#L219-L223)); the code above is what decides.

### Weight values

No weight value changed in this part of the commit.

## Why it matters for ranking (interpretation)

- The labels this skip protects against include `fast_reply_spam_post` and `gibberish_post` (which add `SpamHighRecall`) and `llm_slop_post` (`RiskyHighVizReply`); a `SpamHighRecall` post is dropped for non-authors in out-of-network recommendations (see the 2026-12-04 entry).
- Two more everyday cases are now protected: answering people under someone's quote of your post, and replying inside a conversation you started.
- For account-level actions, replies that were invited no longer count as evidence against the account in the same way.
- Not visible in the repo: whether ordinary threads with open replies carry `conversationControl` data. The code only finds the thread starter there, and the test only shows it under reply-setting variants, so it is unclear whether the thread-owner case covers every thread or mainly those with reply settings.
- Not visible either: the classifier behind these labels, and the real follower ceiling above which accounts skip these rules.

## What to do differently

- Answer the people who quote you, in the replies under their quote. That is now treated like replying back.
- Keep conversations going in threads you started; quick replies there are covered.
- Unchanged: fast replies under strangers' posts that never mentioned, replied to or quoted you get no such skip.

## Confidence

medium: the new reasons and the wider stop are plain in the diff.
How often the thread-owner case applies depends on `conversationControl` data that is not visible in the repo.
