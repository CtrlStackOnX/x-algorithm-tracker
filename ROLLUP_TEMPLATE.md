---
title: "Rollup: <Month YYYY> in X's For You algorithm"
summary: "<one-sentence takeaway for the month, in plain words; used in feed.xml>"
date: YYYY-MM-DD            # date the rollup was written (America/New_York)
source: rollup
period: YYYY-MM             # the month covered
entries:                    # every entry dated in that month, oldest first
  - entries/<file>.md
upstream_ref: <upstream_ref of the month's last entry, or "none" if there were no entries>
compared_to: <compared_to of the month's first entry, or "none">
confidence: medium          # high | medium | low, never higher than the lowest entry it relies on
---

# \<Title\>

<!-- File name: entries/YYYY-MM-DD-rollup-YYYY-MM.md, where the first date is the day it was written
and the last part is the month covered. Example: entries/2027-01-04-rollup-2026-12.md
A rollup lives in entries/, so links to files at the top of the repository start with ../,
such as ../CORRECTIONS.md. -->

One short paragraph: the month covered, how many entries it had, and the upstream compare range
from `compared_to` to `upstream_ref`. A rollup adds no new facts. Every claim links to the entry it
comes from, and through it to the pinned lines.

## Entries this month

| Date | Title | Confidence |
| --- | --- | --- |
| YYYY-MM-DD | [Entry title](YYYY-MM-DD-repo-short-slug.md) | medium |

## What changed

Facts only, grouped by theme rather than by date (for example: weights, filters, labels, candidate
sources). Each point links to its entry. Use the terms in [GLOSSARY.md](GLOSSARY.md).

## Weights over the month

Say whether the README's key weights changed this month. If they did, list each changed weight with
its value at the start and end of the month, in both `home-mixer` and `vm-ranker`, linked to the
pinned lines. If not, say "No weight changes this month."

## Corrections this month

List corrections made this month from [CORRECTIONS.md](CORRECTIONS.md), or say "None."

## What it adds up to (interpretation)

Clearly labeled interpretation. What the month's changes mean together, and what the code still
does not tell us.

## What to do differently

Practical, specific steps for small creators and devs, based only on this month's entries. Say
plainly when the answer is "nothing new".

## Confidence

high / medium / low, and why. A rollup is never more confident than the entries it relies on.

<!-- A month with no entries still gets a short rollup: the title, the summary "No ranking-relevant
changes were published in <Month YYYY>.", an empty-entries note, and the corrections section. -->
