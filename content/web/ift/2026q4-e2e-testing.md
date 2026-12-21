---
title: Website E2E Testing
tags:
  - "2026q4"
  - "web"
  - "ift"
draft: false
description: Add nightly end-to-end browser tests for status.app and logos.co so broken pages, missing key elements, and navigation regressions are caught before users report them.
---

`ift-ts:web:ift:2026q4-e2e-testing`

## Description

[status.app](https://status.app/) ([status-im/status-web](https://github.com/status-im/status-web)) and [logos.co](https://logos.co/) ([logos-co/logos-web](https://github.com/logos-co/logos-web)) have nothing that checks the live sites in real browsers on a schedule; regressions surface through users, stakeholders, or the team.
Q4 adds an end-to-end suite to each monorepo that loads the production sites in Chromium and Firefox, asserts that critical pages and elements are present, and walks the main navigation paths.
Both suites run every night through GitHub Actions and report failures to the team.
Playwright is the proposed runner since it covers both browsers; reuse the existing e2e tooling in `status-web` where it fits.

## Task List

### status.app E2E suite

* fully qualified name: `ift-ts:web:ift:2026q4-e2e-testing:status-app`
* owner: Jules
* status: done
* start-date: 2026/10/05
* end-date: 2026/12/21

#### Description

Set up the e2e harness for the `status.app` app in `status-web` and cover the highest-traffic pages: home, apps and downloads, blog and blog search, help, Keycard, and legal pages.
Check that each page loads without errors, that key elements (navigation, hero, calls to action, download links, footer) are visible, and that navigating between pages, opening blog posts, and switching languages lands on the expected URL.

#### Deliverables

- PRs in `status-im/status-web` adding the e2e configuration and the status.app suite, runnable locally against production or a preview URL.
- Smoke tests for critical pages and key elements, plus navigation tests for the main user journeys, passing in Chromium and Firefox.
- [status-im/status-web#1348](https://github.com/status-im/status-web/pull/1348) test(e2e): add daily status.app suite
- [feat(e2e): run daily suite on firefox](https://github.com/status-im/status-web/pull/1390)
- Established the operational status.app E2E suite; subsequent coverage and framework changes move to maintenance.
- [fix(e2e): search blog posts by their full title](https://github.com/status-im/status-web/pull/1439)

### logos.co E2E suite

* fully qualified name: `ift-ts:web:ift:2026q4-e2e-testing:logos-co`
* owner: Jules
* status: done
* start-date: 2026/10/19
* end-date: 2026/12/21

#### Description

Set up the e2e harness in `logos-web` and cover the main pages: home, tech stack, release and download pages, Circles, forms, and the newsletter signup (without submitting).
Cover the new `/media` article and podcast routes once they reach production through [[web/logos/2026q4-logos-media-migration|Logos Media]], and check that a sample of `blog.logos.co` URLs redirect to them after the cutover.

#### Deliverables

- PRs in `logos-co/logos-web` adding the e2e configuration and the logos.co suite, runnable locally against production or a preview URL.
- Smoke tests for critical pages and key elements, plus navigation tests for the main user journeys, passing in Chromium and Firefox.
- `/media` coverage and a redirect sample added after the media cutover.
- [logos-co/logos-web#273](https://github.com/logos-co/logos-web/pull/273) test(e2e): add daily e2e suite for the web site
- [feat(e2e): run daily suite on firefox](https://github.com/logos-co/logos-web/pull/320)
- Established the operational logos.co E2E suite; subsequent coverage and framework changes move to maintenance.

### Nightly runs and reporting

* fully qualified name: `ift-ts:web:ift:2026q4-e2e-testing:nightly-ci`
* owner: Jules
* status: done
* start-date: 2026/11/02
* end-date: 2026/12/21

#### Description

Run both suites every night against production through scheduled GitHub Actions workflows, with manual dispatch for on-demand runs.
Keep the runs trustworthy: retry once before failing, keep traces and screenshots of failures, and notify the team so a red run gets triaged under [[web/ift/2026q4-maintenance|Web Maintenance]] instead of going unnoticed.

#### Deliverables

- Scheduled workflows in `status-web` and `logos-web` running the Chromium and Firefox projects nightly.
- Failure artifacts (traces, screenshots) attached to each failed run.
- Failure notifications sent to an agreed channel or opened as GitHub issues.
- Analytics requests blocked during test runs so nightly visits do not skew site analytics.
- A short README note on running the suites locally and adding a test.
- [status-im/status-web#1348](https://github.com/status-im/status-web/pull/1348) test(e2e): add daily status.app suite
- [logos-co/logos-web#273](https://github.com/logos-co/logos-web/pull/273) test(e2e): add daily e2e suite for the web site
- [logos-co/logos-web#283](https://github.com/logos-co/logos-web/pull/283) fix(e2e): check GitHub releases through the API
- [status-im/status-web#1360](https://github.com/status-im/status-web/pull/1360) fix(e2e): check GitHub releases through the API
- [status-im/status-web#1364](https://github.com/status-im/status-web/pull/1364) fix(e2e): bump Playwright to 1.65 for Ubuntu 26.04 runners
- [logos-co/logos-web#290](https://github.com/logos-co/logos-web/pull/290) chore(ci): open daily Playwright upgrade PRs with Dependabot
- [status-im/status-web#1365](https://github.com/status-im/status-web/pull/1365) chore(ci): open daily Playwright upgrade PRs with Dependabot
- [chore(ci): request reviewers on Playwright upgrade PRs](https://github.com/status-im/status-web/pull/1400)
- [chore(ci): request reviewers on Playwright upgrade PRs](https://github.com/logos-co/logos-web/pull/338)
- [fix(e2e): abort the run when the site does not answer](https://github.com/status-im/status-web/pull/1399)
- [fix(e2e): abort the run when the site does not answer](https://github.com/logos-co/logos-web/pull/336)
- Established operational nightly E2E runs and reporting; subsequent work focuses on maintenance and enhancements.
