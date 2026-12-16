---
title: "The invited-reply skip now walks up the thread: up to 8 posts, plus the thread's first post"
summary: "Upstream commit 716b6831 changes the invited-reply check in the abuse-enforcement rules from looking only at the post right above a reply to walking up to 8 posts up the thread and then checking the conversation's first post, so a reply deep in a thread you were tagged in, quoted in, or started can now skip the automatic reply-spam labels."
date: 2026-12-16
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/613091db2800fe843e3a3957eb3edf44e71215aa...716b683178296a7b109de7c3b16273d7d2ebb040
  - https://github.com/xai-org/x-algorithm/commit/716b683178296a7b109de7c3b16273d7d2ebb040
upstream_ref: 716b683178296a7b109de7c3b16273d7d2ebb040
compared_to: 613091db2800fe843e3a3957eb3edf44e71215aa
confidence: high
---

# The invited-reply skip now walks up the thread: up to 8 posts, plus the thread's first post

Upstream commit [`716b6831`](https://github.com/xai-org/x-algorithm/commit/716b683178296a7b109de7c3b16273d7d2ebb040) (committed 2026-12-16 05:28 UTC), compared with
[`613091db`](https://github.com/xai-org/x-algorithm/compare/613091db2800fe843e3a3957eb3edf44e71215aa...716b683178296a7b109de7c3b16273d7d2ebb040).
The [2026-12-16 entry](2026-12-16-repo-future-time-5m-signal.md) for the same commit covered the ranking changes and listed the abuse-enforcement reply-chain checks only as "other parts".
This entry covers that part.
It extends the invited-reply skip described in the [2026-12-04 catch-up entry](2026-12-04-repo-dec-2-3-release-catch-up.md) and the [2026-12-12 entry](2026-12-12-repo-invited-reply-quote-thread-owner.md).

First spotted by @ThePeterMick: <https://x.com/ThePeterMick/status/2133111971918623128>

## What changed

### 1. Background: the labels this skip protects against (unchanged)

The post rules add a 30-day [label](../GLOSSARY.md#label-safety-label) to a reply when the scoring model flags it as `llm_slop_post`, `gibberish_post` or `fast_reply_spam_post`
([`service-lib/rules/enforcement_post.yaml` L39-L58](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/rules/enforcement_post.yaml#L39-L58)):

```yaml
  - id: act_add_llm_slop_post_label
    when: '"llm_slop_post" in score.labels'
    then:
      kind: act_add_post_labels_v2
      labels: ["RiskyHighVizReply"]
      ttl_msec: 2592000000
```

`gibberish_post` and `fast_reply_spam_post` add `SpamHighRecall` with the same `ttl_msec` (2,592,000,000 ms = 30 days).
Before any label rule, the same file skips allowlisted posts and users, accounts at or above a follower-count threshold, and accounts with a high credibility score
([L4-L37](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/rules/enforcement_post.yaml#L4-L37)).
Both thresholds are written as `12.34`, with a comment that production uses a different value "to reduce gaming".
The always-on checks skip grey-badge (Government verified) accounts and invited replies, and the invited-reply check also skips when the answer is unknown
([`service-lib/src/safety_checks.rs` L172-L186](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/safety_checks.rs#L172-L186)):

```rust
        skip_statuses: vec![INVITED_REPLY.reason.into(), INVITED_REPLY_UNKNOWN.reason.into()],
```

### 2. New: the check walks up the thread instead of reading only the parent

Before this commit, the service read the reply's parent post and decided from that post alone
([`service-lib/src/invited_reply.rs` at `613091db`, L220-L223](https://github.com/xai-org/x-algorithm/blob/613091db2800fe843e3a3957eb3edf44e71215aa/abuse-enforcement-service/service-lib/src/invited_reply.rs#L220-L223)).
Now it calls a new `evaluate_parent_chain` ([`invited_reply.rs` L252](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/invited_reply.rs#L252)).

The hop limit is a new constant ([`invited-core/src/lib.rs` L156](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/invited-core/src/lib.rs#L156)), set as the default in the service ([`invited_reply.rs` L122-L123](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/invited_reply.rs#L122-L123)), with a 2-second budget for the whole walk ([L27](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/invited_reply.rs#L27)):

```rust
pub const DEFAULT_MAX_CHAIN_HOPS: usize = 8;
```

How the walk works ([`invited_reply.rs` L289-L399](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/invited_reply.rs#L289-L399)):

- If the parent already invites the reply, or the parent is the replier's own post, the answer comes from the parent alone, as before ([L289-L293](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/invited_reply.rs#L289-L293)).
- Otherwise it follows `in_reply_to_post_id` upward. The counter starts at 1 for the parent and the loop runs while it is below 8, so at most 8 posts are read including the parent. It stops at the first post that invites the replier, at a deleted post, at a loop, or on a lookup error ([L308-L367](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/invited_reply.rs#L308-L367)).
- If nothing up the chain invited the replier, it also fetches the conversation's first post (the root), when it has not already been read ([L369-L399](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/service-lib/src/invited_reply.rs#L369-L399)). The root is checked even when it sits more than 8 posts up; the service records this case as `invited_root_jump`.

What counts as an invite on a post up the chain ([`invited-core/src/lib.rs` L173-L200](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/invited-core/src/lib.rs#L173-L200)):

```rust
    if ancestor.author_id == Some(replier_id) {
        return if is_root {
            Some(InvitedReason::ThreadOwner)
        } else {
            None
        };
    }
    if ancestor.typed_mentions.contains(&replier_id) {
        return Some(InvitedReason::TypedMention);
    }
    if ancestor.in_reply_to_user_id == Some(replier_id) {
        return Some(InvitedReason::RepliedTo);
    }
    if ancestor.quoted_user_id == Some(replier_id) {
        return Some(InvitedReason::Quoted);
    }
```

- A post up the chain that typed the replier's handle, was a reply to the replier, or quoted the replier counts.
- A post the replier wrote in the middle of the chain does not count. Only the thread's first post counts when the replier wrote it.
- If a lookup fails or the 2-second budget runs out before an invite is found, the result is "unknown" rather than "not invited" ([`lib.rs` L284-L292](https://github.com/xai-org/x-algorithm/blob/716b683178296a7b109de7c3b16273d7d2ebb040/abuse-enforcement-service/invited-core/src/lib.rs#L284-L292)), and "unknown" is also a skip status (section 1).

## Why it matters for ranking (interpretation)

- These rules decide whether a reply gets a 30-day reply-spam label. They are not For You weights, and no weight changed in this commit.
- Before, joining a conversation you were tagged in, but replying to someone further down, got no protection. Now a reply anywhere in a thread whose first post tagged you, quoted you or was yours is treated as invited, because the root is always checked, not only when it is within 8 posts.
- A tag in the middle of a long thread protects your replies only within 8 posts below it, unless it is also the first post.
- What the labels then do to reach (notifications, out-of-network distribution) is not decided in this code, so this entry does not claim a specific effect.
- The follower and credibility thresholds that skip the check are hidden (`12.34` placeholders), so the repo does not tell you whether your account is above them.

## What to do differently

- Replying inside threads where you were tagged, quoted, or that you started is now protected from these labels at any depth below the first post, so there is less reason to reply only to the tagging post itself.
- Replies in threads that never invited you get no protection. Fast, generic replies there are exactly what `fast_reply_spam_post` and `llm_slop_post` are named for.

## Confidence

high for the facts: the hop limit is a literal `8` in the diff and the walk and root lookup are plain code in `invited_reply.rs`.
low for the effect on reach: what the `RiskyHighVizReply` and `SpamHighRecall` labels do afterwards is not in this code, and the skip thresholds are hidden.
