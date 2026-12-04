---
title: "<short, plain-language title>"
summary: "<one-sentence takeaway in plain words; used in feed.xml>"
date: YYYY-MM-DD            # date the entry was written (America/New_York)
source: repo                # repo | xopensource
source_links:
  - <compare or commit URL, or post URL>
upstream_ref: <full commit sha (repo) or post id (xopensource)>
compared_to: <previous upstream sha, repo entries only>
confidence: high            # high | medium | low
# updates:                  # optional, when an existing entry is corrected
#   - "Updated YYYY-MM-DD: what changed and why"
---

# \<Title\>

<!-- For a monthly rollup, use ROLLUP_TEMPLATE.md instead. -->

<!-- Optional. Include when an existing entry is corrected.
Updated YYYY-MM-DD: what changed and why.
-->

## What changed

Facts only. Every claim cites evidence: a commit or compare link, the file path, and the exact
changed lines (short excerpts in code blocks). For an @XOpenSource post, link the post and quote
the relevant words. Use the terms as defined in [GLOSSARY.md](GLOSSARY.md); if a new term is
needed, add it there in the same pull request.

## Why it matters for ranking (interpretation)

Clearly labeled interpretation. Say what the change likely does to how posts are ranked or shown,
and what the code does not tell us.

## What to do differently

Practical, specific steps for small creators and devs. Say plainly when the answer is "nothing".

## Confidence

high / medium / low, and why (for example: "high: the weight is a literal constant in the diff" or
"low: the flag is off by default and production use is not visible in the repo").
