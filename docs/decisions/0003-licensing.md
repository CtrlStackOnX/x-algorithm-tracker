# 3. License writeups under CC BY 4.0, keep upstream excerpts under Apache 2.0, and the Code of Conduct under CC BY-SA 4.0

Date: 2026-12-04

## Status

Accepted

## Context

The repository mixes three kinds of text, each with a different owner:

- the tracker's own writing: entries, README, methodology and the other documentation,
- short excerpts of code quoted from [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm), which X publishes under the Apache License 2.0,
- the Code of Conduct, adapted from the [Contributor Covenant 3.0](https://www.contributor-covenant.org/), which is published under CC BY-SA 4.0.

The writing is meant to be read, quoted and passed on, with credit and a way back to the source.
It is prose, not software, and a quote from someone else's code can't be relicensed.

## Decision

- The tracker's own writing is licensed under [Creative Commons Attribution 4.0](../../LICENSE) (`CC-BY-4.0`).
  It was added in [#3](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/3).
- Quoted code excerpts stay under the upstream Apache License 2.0, always with a link to their source.
- [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md) stays under CC BY-SA 4.0, as its license requires for adaptations, with its attribution kept.
  It was added in [#6](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/6).

## Consequences

- Anyone may share and adapt the writing for any purpose, including commercial use, as long as they give credit.
- The README states all three licenses, and `CITATION.cff` declares `CC-BY-4.0`.
- Excerpts stay short, and each one links its exact lines, so the Apache 2.0 terms are easy to meet.
- A change to any of these licenses needs a new record.
  Writing that was already published stays available under the license it was published with.
