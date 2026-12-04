# Decision records

This folder keeps a short record of each significant decision about how the tracker is run: what was decided, why, and what follows from it.
The records use Michael Nygard's [architecture decision record](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) format: Status, Context, Decision and Consequences.

Records are numbered in the order the decisions were made and are never renumbered.
A record is not rewritten when a decision changes.
Instead, a new record is added, and the old one's status becomes "Superseded by" the new one.
A wording fix that does not change the decision can be made in place.

| No. | Decision | Status | Date |
| --- | --- | --- | --- |
| [0001](0001-disable-github-actions.md) | Keep GitHub Actions disabled | Accepted | 2026-12-04 |
| [0002](0002-pull-request-per-change.md) | Publish every change as a pull request, merged with the admin bypass and reviewed afterward | Accepted | 2026-12-04 |
| [0003](0003-licensing.md) | License writeups under CC BY 4.0, keep upstream excerpts under Apache 2.0, and the Code of Conduct under CC BY-SA 4.0 | Accepted | 2026-12-04 |
| [0004](0004-track-both-weight-copies.md) | Track both the home-mixer and vm-ranker weight copies | Accepted | 2026-12-04 |
| [0005](0005-date-based-versions.md) | Use date-based release versions instead of Semantic Versioning | Accepted | 2026-12-04 |

To add a record, copy the shape of an existing one, use the next number, and add a row here in the same pull request.
