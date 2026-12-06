# Corrections

This tracker will be wrong sometimes. The published upstream code is the source of truth.

## How to report an error

Open a GitHub Issue and include a link to the exact lines at a specific upstream commit. If the problem is a security issue rather than a factual error, use [private vulnerability reporting](SECURITY.md) instead.

## How a correction is made

The maintainer checks the report against the published code, then updates the entry in a pull request. The entry gets a short note of the form `Updated YYYY-MM-DD: what changed and why`. Pull requests are squash-merged. Each correction is also recorded in the log below.

## Corrections log

| Date | Entry | What was wrong | What changed | Issue |
| --- | --- | --- | --- | --- |
| 2026-12-04 | [entries/2026-12-04-repo-engagement-bait-heads-excluded.md](entries/2026-12-04-repo-engagement-bait-heads-excluded.md) | Cited the vm-ranker copy of the weights (like 0.5, share 2.0, click 0.3) as "the published default weights," and called reply 5.0 the largest published weight. Those figures are real, but they are the `vm-ranker/params.rs` defaults. The home-mixer headline defaults (used in the baseline entry) are like 0.708, share 2.118, click 0.274. In both copies, share-via-copy-link is 20.0, which is larger than reply. | Clarified that the cited numbers are the vm-ranker copy, pointed to the home-mixer headline defaults, and fixed the "largest weight" claim. | — (found in review) |
| 2026-12-06 | [README.md, Current key weights](README.md#current-key-weights) and [entries/2026-12-05-repo-vm-ranker-scores-with-new-weights.md](entries/2026-12-05-repo-vm-ranker-scores-with-new-weights.md) | The weights-table caveat said upstream names only `home-mixer/params/param.rs` as synced to the primary production values and "does not say the same about `vm-ranker/params.rs`". Since upstream commit `e19d150d` the README sentence names both files ([README L432](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/README.md#L432)). The 2026-12-05 entry did not mention this change. | Rewrote the caveat to match the upstream README, added an Updated note to the 2026-12-05 entry and to decision record 0004. | — (found in review) |
