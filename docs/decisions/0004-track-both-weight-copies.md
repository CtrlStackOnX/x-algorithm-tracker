# 4. Track both the home-mixer and vm-ranker weight copies

Date: 2026-12-04

## Status

Accepted

Updated 2026-12-06: At upstream commit [`e19d150d`](https://github.com/xai-org/x-algorithm/commit/e19d150d054046b0df526ebd21ac50d818167626) the README names both files as synced to the primary production values ([README L432](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/README.md#L432)) and `ComputeValueModel` is on by default. The Context below describes the code as of 2026-12-04. The decision to track both copies stands, since the code still does not show live experiment splits.

## Context

Upstream defines the ranking weights in two files: `home-mixer/params/param.rs` and `vm-ranker/params.rs`.
Most values match, but some do not.
For example, like is 0.708 in `home-mixer` and 0.5 in `vm-ranker`.
Upstream says it syncs its defaults to the primary production values and names `home-mixer/params/param.rs` as its example.
It does not say the same about `vm-ranker/params.rs`.
The `vm-ranker` copy only computes scores when `ComputeValueModel` is on, and that switch is off by default.
The published code does not show which copy serves live traffic.

On 2026-12-04, the day's entry quoted the `vm-ranker` values as "the published default weights".
A review after publication found that they did not match the baseline entry, and the two files turned out to be the cause.
The entry was corrected in [#4](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/4), and the correction is the first one in the [corrections log](../../CORRECTIONS.md).

## Decision

The tracker tracks both copies and does not pick one as the live value.

- The README's "Current key weights" table shows both copies side by side, each value linked to its lines at a pinned commit, with the same values in `latest.json` ([#7](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/7)).
- When an entry quotes a weight, it names the file it comes from.
- Prose uses the `home-mixer` values as the headline numbers, because that is the file upstream names as synced to production, but never presents them as what runs live.

## Consequences

- Readers see where the two copies differ and can judge for themselves.
- A weight change in either file is ranking-relevant and can be an entry.
  The weights table is regenerated whenever a reviewed commit changes either file.
- The table and the entries carry a caveat that the published defaults may differ from live values, and [METHODOLOGY.md](../../METHODOLOGY.md#known-limits) lists this as a known limit.
- If upstream ever says which copy is live, or removes one, this record should be superseded.
