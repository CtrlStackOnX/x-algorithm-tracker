# Methodology

This page explains how the tracker decides what to write, how it backs up what it says, and what it cannot see.
It is background reading, not a set of steps.
To send a correction or help with a change, see [CONTRIBUTING.md](CONTRIBUTING.md).
For the shape of an entry, see [TEMPLATE.md](TEMPLATE.md).
Terms such as *head*, *in-network* and *feature switch* are defined in [GLOSSARY.md](GLOSSARY.md).
The reasons behind the main choices described here are recorded in [docs/decisions/](docs/decisions/README.md).

## What the tracker watches

It watches two sources, and only these two:

- **The upstream repository.**
  New commits on the `main` branch of [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm), where X publishes the code behind its For You feed under the Apache License 2.0.
- **Posts from [@XOpenSource](https://x.com/XOpenSource).**
  This is X's account for the open-source release.
  The tracker looks for posts about ranking, filters, reply or link handling, and visibility.

It does not watch other upstream branches, upstream issues or pull requests, other accounts, the live app, or any X API.

The watcher is an automated process.
It runs on its own, and the tracker does not promise a schedule or a response time.
Upstream gets commits on most days, and an entry appears after the watcher has noticed and read a new one.
For example, upstream commit `e7afa63d` was committed at 05:55 UTC on 2026-12-04, and its entry went live about twelve minutes later.
That is one data point, not a guarantee.
The `updated` field in [`latest.json`](latest.json) is the time of the most recent update, in UTC.

## How it reads a commit

Every upstream commit is titled "Open-source X Recommendation Algorithm", so the commit message says nothing about what changed.
The watcher reads the code instead.
It compares the new commit with the last commit it compared against and reads the difference.
One upstream commit can touch dozens of files.
The commit that the 2026-12-04 entry covers touched 82.

Each entry records both commits, as `upstream_ref` (the new one) and `compared_to` (the previous one), and links the GitHub compare view for the pair.
You can open the same comparison and check the work.

An AI model does the reading and the drafting; it is not a fixed script.
That is the reason every claim is linked to code you can open yourself, and the reason corrections matter.

## What counts as a ranking-relevant change

An entry is written only when a change can alter which posts are shown, in what order, or to whom.
That covers:

- weights and the signals the ranker predicts,
- filters, penalties and boosts,
- candidate sources (where posts come from before ranking),
- reply and link handling,
- visibility rules,
- switches that turn any of the above on or off, such as a default that flips from off to on,
- and official statements about these from @XOpenSource.

A change is not ranking-relevant, and gets no entry, when it is:

- a refactor, rename or cleanup,
- a test or a build file,
- serving infrastructure, such as embedding tables, checkpoint storage, or GPU kernels,
- or a change that only affects shadow traffic or logging.

Shadow traffic is a test run on the side, whose results do not change what people see.

Some commits mix both kinds.
When that happens, the entry covers the ranking parts and says in a sentence what was left out and why.
The [2026-12-04 entry](entries/2026-12-04-repo-engagement-bait-heads-excluded.md) is an example: it says most of that commit was infrastructure, and it lists the shadow-traffic and logging changes as having no effect on what is served.

No entry for a commit means the tracker found nothing ranking-relevant in it.
It does not prove that nothing changed.
The tracker can only judge what it can read in the published code.

## How claims are pinned to code

A claim about the code is useful only if you can check it later, after the code has moved on.
So every claim is pinned:

- **Exact lines at one commit.**
  A link points to a file and a line range at a full 40-character commit SHA, never at `main`.
  `main` moves, and line numbers move with it.
  For example, [`vm-ranker/params.rs` L339-L344](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L339-L344) shows one switch exactly as it was at `e7afa63d`.
- **The change itself.**
  Where a line changed, the entry shows the removed and added lines as a short `diff` excerpt and links the compare view.
- **Short excerpts only.**
  Quoted code stays under the upstream Apache License 2.0 and always links to its source.
- **Posts by link and quote.**
  For an @XOpenSource post, the entry links the post and quotes the relevant words.
- **Short and full SHAs.**
  Prose shortens a commit to its first 8 characters for reading.
  Links and front matter carry the full SHA.

To check a claim, open its link and read the lines.
If they do not say what the entry says, that is an error worth [reporting](CORRECTIONS.md).

## Facts, guesses and recommendations

Every entry keeps three kinds of statement apart, in separate sections of the [template](TEMPLATE.md):

- **Facts** are what the published code or the post says, with a pinned link.
  They live under "What changed".
  A fact can also describe code that did not change, when it is needed to understand the change that did.
- **Guesses** are the tracker's interpretation of what a change probably does to ranking, and what the code does not tell us.
  They live under "Why it matters for ranking (interpretation)".
- **Recommendations** are practical steps for small creators and developers.
  They live under "What to do differently".
  The honest answer is sometimes "nothing", and the entry says so.

Each entry ends with one confidence level and the reason for it.
It describes how well the evidence supports the interpretation, not how big the change is.

- **High.**
  The value or behavior is plainly in the code, and its effect is direct.
  For example, a weight that is a literal constant in the diff.
- **Medium.**
  The code is clear, but the effect depends on things outside the repository, such as labels, trained models, or experiments.
- **Low.**
  The change sits behind a switch that is off by default, live use is not visible in the repository, or the interpretation is mostly inference.

These levels are a judgment, not a calculation.
The reason written next to the level is the part to read.

## The key weights table

The README has a table of the current key weights.
Each row is one predicted signal, with its default in `home-mixer` and in `vm-ranker` side by side, because upstream publishes the weights in two places (see [Known limits](#known-limits)).
Every value is read from the code at one pinned commit and links to its exact lines.
A dash means that file does not define that parameter.

The table is regenerated, not hand-edited, whenever a commit that the tracker reviews changes either file.
The commit and date above the table say what it was read from, so that commit can be older than upstream's newest one.
The same values are in `latest.json` under `weights`, for scripts.
The table lists the plain per-signal weights only.
Boosts, out-of-network factors and video-carousel parameters are separate and are not in it.

## Monthly rollups

On the first business day of each month (a weekday that is not a US federal holiday), the tracker publishes a rollup of the previous month's entries.
A rollup is an entry with `source: rollup`, named `entries/YYYY-MM-DD-rollup-YYYY-MM.md`, where the first date is the day it was written and the last part is the month it covers.
It follows [ROLLUP_TEMPLATE.md](ROLLUP_TEMPLATE.md).

A rollup adds no new facts.
It groups the month's changes by theme, links every claim to the entry it came from, notes any weight changes and corrections, and then gives its own interpretation and recommendations, labeled as such.
Its confidence is never higher than that of the entries it relies on.
A month with no entries still gets a short rollup that says so.
The first rollup will cover December 2026, since the tracker started on 2026-12-03.

## Review and publishing

Each entry is published as its own pull request, from a branch named `entry/<date>-<slug>`, and squash-merged into `main`.
This is a one-maintainer project, and the pull request does not wait for a second person.
There is no approval step before an entry goes live.
The pull request is the public record: what changed, when, and why.
The reasons for this setup are in [decision 0002](docs/decisions/0002-pull-request-per-change.md).

Each new entry, including a rollup, also adds an item to the Atom feed, [`feed.xml`](feed.xml), in the same pull request.
The item's summary is the entry's one-line `summary` from its front matter.

Review happens afterward.
The maintainer and any reader can read what was published, and mistakes are fixed through the corrections process below.
That is how the first correction was found.

The first two entries were pushed to `main` directly, before pull requests were used for entries.

## Corrections

Errors are fixed in the open.
Anyone can report one, using the [Factual correction form](https://github.com/CtrlStackOnX/x-algorithm-tracker/issues/new?template=factual-correction.yml) and a link to the exact lines at a specific upstream commit.
A correction changes the entry in a pull request, adds an `Updated YYYY-MM-DD` note to the entry, and is logged in [CORRECTIONS.md](CORRECTIONS.md).
Entries are not silently rewritten.

## Known limits

The tracker reads published code.
It does not observe the live feed, run experiments, or measure anyone's reach.
Here is what that means in practice.

- **Published defaults may differ from live values.**
  Upstream says that many tunable values are read from a configuration system rather than written into the code, and that it runs scripts that set the defaults in the repository to the primary production values, with `home-mixer/params/param.rs` as its example.
  It also aims to show experiments that run on a notable share of traffic, such as 10% or more, so smaller experiments may not appear.
  Both statements are in the upstream [README, L430-L432](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/README.md#L430-L432).
  The first line of `param.rs` records when it was last synced with that configuration ([L1](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/home-mixer/params/param.rs#L1)), so the file can lag behind it.
- **Some things run outside the repository.**
  The code shows how labels are read, but not how or when they are assigned to a post, so which posts get a given label cannot be seen here.
  The classifiers that assign labels, the trained models, and the live state of feature flags are likewise not visible.
  The weights multiply the model's predicted probabilities, so they cannot give you the score of any real post.
- **The weights exist in two copies.**
  `home-mixer/params/param.rs` and `vm-ranker/params.rs` both define them, and they differ, for example like is 0.708 in one and 0.5 in the other.
  The `vm-ranker` copy only computes scores when `ComputeValueModel` is on, and its default is off ([L295-L300](https://github.com/xai-org/x-algorithm/blob/e7afa63da5c74739873b29ba8eda293a731f5d78/vm-ranker/params.rs#L295-L300)).
  Which copy serves live traffic is unknown, so the tracker shows both and does not pick one ([decision 0004](docs/decisions/0004-track-both-weight-copies.md)).
  The 2026-12-04 entry once quoted the `vm-ranker` copy as if it were the headline defaults; that was corrected and is the first item in the [corrections log](CORRECTIONS.md).
- **Weights are not counts.**
  Upstream's own comment in `param.rs` warns against reading weight ratios as "one report cancels N likes", because the weights apply to predicted probabilities, not raw counts.
  The tracker follows that reading.
- **A reading can be wrong.**
  An AI model drafts the entries, and it can misread code or miss a change.
  Pinned links and the corrections process exist because of that.
- **The tracker describes the code, not your account.**
  Nothing in an entry predicts what will happen to a particular post or account, and nothing here is advice.
  See the disclaimer in the [README](README.md#disclaimer).
