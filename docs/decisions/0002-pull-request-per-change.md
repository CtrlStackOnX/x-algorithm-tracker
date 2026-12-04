# 2. Publish every change as a pull request, merged with the admin bypass and reviewed afterward

Date: 2026-12-04

## Status

Accepted

## Context

The tracker has one maintainer and an automated watcher that drafts and publishes entries.
On 2026-12-04, `main` was protected with a ruleset.
It requires a pull request with one approval and squash merging, keeps history linear, blocks force pushes and deletion, and requires signed commits.
A single maintainer cannot satisfy the approval rule, because GitHub does not let the author of a pull request approve it.
The ruleset lets repository admins bypass it.

The first two entries, on 2026-12-03 and 2026-12-04, were pushed straight to `main` before the ruleset existed, so they have no pull request.
The maintainer wanted the watcher to keep publishing on its own, but with a pull request for each change, merged with the owner's permissions.
The flow was tested on 2026-12-04 with two throwaway pull requests ([#1](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/1) and [#2](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/2)) and has been used for every change since [#3](https://github.com/CtrlStackOnX/x-algorithm-tracker/pull/3).

## Decision

Every change to `main`, whether an entry, a correction or a repository file, is made in its own branch and pull request.
New entries use a branch named `entry/<date>-<slug>`.
The pull request follows the template and is squash-merged using the admin bypass.
Nobody approves it before it is merged.

Review happens after publication.
The maintainer and any reader can read what was published, and mistakes are fixed through the [corrections process](../../CORRECTIONS.md).

## Consequences

- Every change has a public record: the pull request, its description and checklist, and one squash commit on `main`.
- GitHub signs squash commits made through the web interface and the API, so commits on `main` meet the signed-commit rule without a signing key.
  Commits on the short-lived branches do not need to be signed.
- An entry can go live with a mistake in it, so pinned links and the corrections process matter.
  [METHODOLOGY.md](../../METHODOLOGY.md#review-and-publishing) says this plainly rather than claiming a review that does not happen.
- The bypass is a standing exception to the ruleset.
  If a second maintainer joins, approving each other's pull requests becomes possible, and this record should be revisited.
