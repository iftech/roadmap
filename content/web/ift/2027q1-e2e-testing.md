---
title: E2E Testing
tags:
  - "2027q1"
  - "web"
  - "ift"
draft: false
description: Maintain the nightly end-to-end tests for status.app and logos.co.
---

`ift-ts:web:ift:2027q1-e2e-testing`

## Description

The browser tests built in [[web/ift/2026q4-e2e-testing|2026q4-e2e-testing]] check status.app and logos.co every night in Chromium and Firefox. In Q1, keep them reliable and extend them when the websites change. No new test architecture is planned.

## Task List

### Maintenance

- fully qualified name: `ift-ts:web:ift:2027q1-e2e-testing:maintenance`
- owner: Jinho/JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Keep both nightly suites passing and follow up on every failure. The status.app suite is the first priority because it was failing every night at the end of Q4 ([status-im/status-web#1366](https://github.com/status-im/status-web/issues/1366)). Update the tests as pages change, including the [[web/status/2027q1-status-website|Status website revamp]] and the [[web/logos/2027q1-logos-website-comms|logos.co refresh]].

#### Deliverables

- The status.app nightly suite passing again, with the cause of the failures documented.
- PRs updating the tests for new, changed, and removed pages.
- Each nightly failure fixed or tracked in an issue with an owner.
