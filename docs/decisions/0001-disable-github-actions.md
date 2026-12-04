# 1. Keep GitHub Actions disabled

Date: 2026-12-04

## Status

Accepted

## Context

The repository holds Markdown, JSON and YAML files.
It has no workflows, nothing to build, and nothing to deploy.
GitHub Actions would add a way for code to run with access to the repository, and a set of settings and third-party actions to keep up to date, with nothing to show for it.
The repository settings were reviewed on 2026-12-04, alongside secret scanning, push protection, Dependabot alerts and private vulnerability reporting, which were turned on.

## Decision

GitHub Actions is disabled for this repository.
Checks run locally instead, through pre-commit (see [CONTRIBUTING.md](../../CONTRIBUTING.md#checks-before-you-push)).

## Consequences

- Nothing runs on GitHub when a pull request is opened or merged.
  Lint and file checks are only as good as the local run before a push, so contributors are asked to run them.
- No required status checks can be added to the ruleset while Actions is off.
- **GitHub Pages is not used.**
  This was checked on 2026-12-04.
  GitHub's documentation says a Pages site "will always be deployed with a GitHub Actions workflow run", even when it is published from a branch ([Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)), and community reports describe branch-based sites that stop updating with an "Actions is not allowed" message when Actions is disabled.
  An attempt to turn on branch-based Pages through the API was also refused, because the repository's access token does not have the Pages permission.
  A site that does not update with the repository would need ongoing upkeep, so the tracker publishes through the repository itself and an Atom feed ([`feed.xml`](../../feed.xml)).
  Using Pages would need a new record that supersedes this one.
