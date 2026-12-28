---
title: Status Website
tags:
  - "2027q1"
  - "web"
  - "status"
draft: false
description: Revamp the Status website's UI, copy, performance, and translations, remove unused pages, and keep the site maintained.
---

`ift-ts:web:status:2027q1-status-website`

## Description

Revamp status.app through the four work streams agreed with Volodymyr on 2026/10/01: UI design and copy, performance, cleanup of unused pages, and translation. The revamp was planned for Q4 2026 and moves to Q1 with the same scope, continuing from [[web/status/2026q4-status-website|2026q4-status-website]]. The UI and copy work comes first because translation depends on it.

Alongside the revamp, keep the website maintained and deliver the smaller requests that Status raises during the quarter. The move of images and videos off Cloudinary is tracked under [[web/ift/2027q1-infra|Web Infra]].

## Task List

### Website revamp: UI design and copy update

- fully qualified name: `ift-ts:web:status:2027q1-status-website:revamp-ui-copy`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Revamp the Status website UI and copy so they reflect the privacy focus of the app, based on requirements provided by Volodymyr.
Start with the homepage hero banners, then rewrite copy substantially, replace images, adjust the colour palette towards a calmer, privacy-oriented tone, and recompose page sections.
Reuse existing blocks (image and text, bullet lists) wherever possible, adding new blocks only when the requirements need them.
Make sure the revamped pages work well on mobile, including flows that are currently weak there, such as the Windows download popup.
Assess the requirements with stakeholders before implementation and agree a lighter scope if the workload proves too large for Q1.

#### Deliverables

- Assessed requirements for the homepage and other pages, with agreed scope and acceptance criteria.
- PRs implementing the new copy, images, colours, and section compositions, starting with the homepage hero.
- Desktop and mobile QA of the revamped pages and download flows, with stakeholder review results.

### Website revamp: Performance

- fully qualified name: `ift-ts:web:status:2027q1-status-website:revamp-performance`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Measure and improve Status website performance, building on the existing [IFT Pulse](https://ift-pulse.vercel.app/website-performance/status-app) dashboard.
Evaluate content loading times across different locations for desktop and especially mobile, identify bottlenecks, and ship prioritized improvements.
Run this work progressively, in parallel with the UI revamp where capacity allows.

#### Deliverables

- Baseline loading-time measurements by location and device type.
- A prioritized list of identified performance issues.
- PRs for the improvements, with before and after measurements.

### Website revamp: Cleanup of unused pages

- fully qualified name: `ift-ts:web:status:2027q1-status-website:revamp-cleanup`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Simplify the Status website by removing old pages that are no longer relevant, keeping the site light.
Check each candidate page's organic search traffic and ranking before removal, keeping or updating pages that still matter for search.
Add redirects for removed pages where needed so existing links and search results do not break.

#### Deliverables

- An inventory of candidate pages with keep, update, or remove decisions agreed with stakeholders.
- PRs removing or updating pages, with redirects for removed routes.
- Verification that sitemap, internal links, and redirects work after cleanup.

### Website revamp: Translation

- fully qualified name: `ift-ts:web:status:2027q1-status-website:revamp-translation`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Translate the Status website into the six or seven languages currently supported by the Status app, once the new copy and site structure from the UI revamp are in place.
Review the current state of website localization support and complete any missing implementation, since the site currently serves English only.
Provide an English base file for translation; the first translation pass will be prepared in-house following the app's translation rules, such as keeping specified terms in English and keeping string lengths comparable so the UI does not break.
Translations will be reviewed internally, with Jinho proofreading Korean, and users will be invited to suggest improvements on GitHub.

#### Deliverables

- Working localization support on the website, with an English base file for translation.
- Translated content for the languages supported by the Status app, with internal review notes.
- Desktop and mobile QA of translated pages for layout and string-length issues.
- A visible link inviting community translation feedback on GitHub.

### Maintenance

- fully qualified name: `ift-ts:web:status:2027q1-status-website:maintenance`
- owner: Jinho/JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Keep status.app and its integrations working as dependencies, content, and app releases change. This covers security updates, the blog and news feeds, release and download links, and production failures.

#### Deliverables

- PRs in `status-im/status-web` for upkeep, dependency updates, and production fixes.

### Ad hoc features

- fully qualified name: `ift-ts:web:status:2027q1-status-website:ad-hoc-features`
- owner: Jinho/JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Deliver the smaller website requests Status raises during the quarter, by priority and capacity. A request that grows into a larger project gets its own roadmap task.

#### Deliverables

- An issue for each request, with the scope agreed with the requester.
- PRs and released features, checked by the requester.
