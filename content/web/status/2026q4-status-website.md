---
title: Status Website
tags:
  - "2026q4"
  - "web"
  - "status"
draft: false
description: Maintain the Status website, revamp its UI, copy, performance, and translations, and implement prioritized ad hoc features.
---

`ift-ts:web:status:2026q4-status-website`

## Description

Continue supporting the Status website in Q4 through recurring upkeep, fixes and improvements to existing functionality, and delivery of new features requested during the quarter.
Maintain the marketing, blog, help, and feed experiences developed in previous quarters.
Revamp the website through four work streams agreed with Volodymyr on 2026/10/01: UI design and copy, performance, cleanup of unused pages, and translation, tackled progressively with the UI revamp first.
Select concrete work with stakeholders as needs arise and record the scope and acceptance criteria in linked issues.

## Task List

### Maintenance

* fully qualified name: `ift-ts:web:status:2026q4-status-website:maintenance`
* owner: Jinho/JulesFiliot
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/15

#### Description

Keep the Status website and its existing integrations working as dependencies, content, and releases change.
Maintain site-specific dependencies and configuration, CMS and feed integrations, release and download information, and deployment health.
Investigate production failures and ship necessary hotfixes, coordinating shared tooling changes with the Web maintenance commitment.

#### Deliverables
- [status-im/status-web#1328](https://github.com/status-im/status-web/pull/1328) fix(status.app): match release titles with or without v prefix
- [status-im/status-web#1327](https://github.com/status-im/status-web/pull/1327) fix(deps): bump next, sharp and next-intl for security advisories
- [status-im/status-web#1330](https://github.com/status-im/status-web/pull/1330) fix(deps): patch next/font for extensionless google font urls
- [status-im/status-web#1329](https://github.com/status-im/status-web/pull/1329) fix(community-dapp): install forge directly in vercel build
- [status-im/status-web#1332](https://github.com/status-im/status-web/pull/1332) chore: prepare OSS Scanner enrollment
- [status-im/status-web#1337](https://github.com/status-im/status-web/pull/1337) chore(community-subgraph): remove dead subgraph package
- [status-im/status-app#22975](https://github.com/status-im/status-app/issues/22975) [News message pop-up] bullet points are shown as a paragraph plus the image is cut on the right and left
- [status-im/status-web#1340](https://github.com/status-im/status-web/pull/1340) fix(status.app): serve markup in the mobile news v2 feed
- [status-im/status-web#1338](https://github.com/status-im/status-web/issues/1338) Next.js 15 is past end-of-life: is Contentlayer blocking the upgrade?
- [acid-info/security-checks#1](https://github.com/acid-info/security-checks/issues/1) Created the Status security audit tracking issue with 24 findings, separating reproduced issues from findings requiring further verification
- [status-im/status-web#1385](https://github.com/status-im/status-web/pull/1385) chore(status.app): remove unused admin and authentication
- [status-im/status-web#1367](https://github.com/status-im/status-web/pull/1367) fix(status.app): allow builds while Ghost is down
- [status-im/status-web#1371](https://github.com/status-im/status-web/pull/1371) fix(status.app): validate greenhouse job id
- [status-im/status-web#1372](https://github.com/status-im/status-web/pull/1372) fix(status-js): cap decompressed share-link data size
- [status-im/status-web#1373](https://github.com/status-im/status-web/pull/1373) fix(portfolio): create api caller per request
- [status-im/status-web#1374](https://github.com/status-im/status-web/pull/1374) fix(status-js): skip messages with malformed signatures
- [status-im/status-web#1375](https://github.com/status-im/status-web/pull/1375) fix(status.app): bound ens name length and labels
- Rotated the expired Vercel deployment GitHub token that caused status.app download links to return server errors.
- [Limit function time during Ghost outages](https://github.com/status-im/status-web/pull/1391)
- [Serve status.app blog feeds from XML snapshots](https://github.com/status-im/status-web/pull/1394)
- [Show a maintenance notice on the blog](https://github.com/status-im/status-web/pull/1393)
- [Prerender the blog maintenance notice](https://github.com/status-im/status-web/pull/1406)
- [Serve static blog maintenance and preserve sitemap URLs](https://github.com/status-im/status-web/pull/1408)
- [Skip Vercel deployments for the docs sync branch](https://github.com/status-im/status-web/pull/1395)
- [Skip Vercel builds for docs and Playwright merges](https://github.com/status-im/status-web/pull/1397)
- [docs(repo): sync docs with develop (up to b5aab33)](https://github.com/status-im/status-web/pull/1386)
- [docs(repo): sync docs with develop (up to 0b22656)](https://github.com/status-im/status-web/pull/1392)
- [docs(repo): sync docs with develop (up to b96f885)](https://github.com/status-im/status-web/pull/1396)
- [docs(repo): sync docs with develop (up to ca1b12a)](https://github.com/status-im/status-web/pull/1398)
- Restored [status.network](https://status.network/) with the infra team.
- [status-im/status-web#1405](https://github.com/status-im/status-web/pull/1405) Upgrade Next.js to 16.4.6
- [status-im/status-web#1416](https://github.com/status-im/status-web/pull/1416) fix: restore blogs and reduce Ghost request load
- [status-im/status-web#1407](https://github.com/status-im/status-web/pull/1407) docs(repo): sync docs with develop (up to eaaa062)
- [status-im/status-web#1415](https://github.com/status-im/status-web/pull/1415) docs(repo): sync docs with develop (up to 494b40a)
- [status-im/status-web#1417](https://github.com/status-im/status-web/pull/1417) docs(repo): sync docs with develop (up to 9094368)
- [status-im/status-web#1418](https://github.com/status-im/status-web/pull/1418) docs(repo): sync docs with develop (up to 8470f22)
- [status-im/status-web#1409](https://github.com/status-im/status-web/pull/1409) chore(analytics): move umami to analytic.status.im
- [status-im/status-web#1411](https://github.com/status-im/status-web/pull/1411) perf(status.app): install only status.app deps on vercel
- [status-im/status-web#1412](https://github.com/status-im/status-web/pull/1412) perf(status.app): prerender localized pages only under \[locale\]
- [status-im/status-web#1413](https://github.com/status-im/status-web/pull/1413) perf(status.app): fail fast on unreachable Ghost during build
- Restored the [Status blog](https://status.app/blog) and [Status Network blog](https://status.network/blog) with complete Ghost article collections, build-time indexes and pagination.
- [Update Status.app footer and legal notices](https://github.com/status-im/status-web/pull/1420)
- [Update the Status.app legal disclaimer copy](https://github.com/status-im/status-web/pull/1421)
- [\[Status app\] Update footer, Terms of Use, and Privacy Policy](https://github.com/status-im/status-web/issues/1419)
- [docs(repo): sync docs with develop (up to ec77828)](https://github.com/status-im/status-web/pull/1425)
- [fix(status.app): port the webpack build config to turbopack](https://github.com/status-im/status-web/pull/1414)
- [fix(ci): run Playwright reviewers on pull_request](https://github.com/status-im/status-web/pull/1427)
- [fix(status.app): stop 500s on malformed share links](https://github.com/status-im/status-web/pull/1436)
- [fix(status-js): accept unpadded and zero-member url data](https://github.com/status-im/status-web/pull/1435)
- [fix(hub): find the unlock receiver without scanning the whole chain](https://github.com/status-im/status-web/pull/1437)

### Website revamp: UI design and copy update

* fully qualified name: `ift-ts:web:status:2026q4-status-website:revamp-ui-copy`
* owner: Jinho/JulesFiliot
* status: not started
* start-date: 2026/10/05
* end-date: 2026/12/31

#### Description

Moved to Q1 2027: [[web/status/2027q1-status-website|2027q1-status-website]].

Revamp the Status website UI and copy so they reflect the privacy focus of the app, based on requirements provided by Volodymyr.
Start with the homepage hero banners, then rewrite copy substantially, replace images, adjust the colour palette towards a calmer, privacy-oriented tone, and recompose page sections.
Reuse existing blocks (image and text, bullet lists) wherever possible, adding new blocks only when the requirements need them.
Make sure the revamped pages work well on mobile, including flows that are currently weak there, such as the Windows download popup.
Assess the requirements with stakeholders before implementation and agree a lighter scope if the workload proves too large for Q4.

#### Deliverables

- Assessed requirements for the homepage and other pages, with agreed scope and acceptance criteria.
- PRs implementing the new copy, images, colours, and section compositions, starting with the homepage hero.
- Desktop and mobile QA of the revamped pages and download flows, with stakeholder review results.

### Website revamp: Performance

* fully qualified name: `ift-ts:web:status:2026q4-status-website:revamp-performance`
* owner: Jinho/JulesFiliot
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Moved to Q1 2027: [[web/status/2027q1-status-website|2027q1-status-website]].

Measure and improve Status website performance, building on the existing ping dashboards.
Evaluate content loading times across different locations for desktop and especially mobile, identify bottlenecks, and ship prioritized improvements.
Run this work progressively, in parallel with the UI revamp where capacity allows.

#### Deliverables

- Baseline loading-time measurements by location and device type.
- A prioritized list of identified performance issues.
- PRs for the improvements, with before and after measurements.

### Website revamp: Cleanup of unused pages

* fully qualified name: `ift-ts:web:status:2026q4-status-website:revamp-cleanup`
* owner: Jinho/JulesFiliot
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Moved to Q1 2027: [[web/status/2027q1-status-website|2027q1-status-website]].

Simplify the Status website by removing old pages that are no longer relevant, keeping the site light.
Check each candidate page's organic search traffic and ranking before removal, keeping or updating pages that still matter for search.
Add redirects for removed pages where needed so existing links and search results do not break.

#### Deliverables

- An inventory of candidate pages with keep, update, or remove decisions agreed with stakeholders.
- PRs removing or updating pages, with redirects for removed routes.
- Verification that sitemap, internal links, and redirects work after cleanup.

### Website revamp: Translation

* fully qualified name: `ift-ts:web:status:2026q4-status-website:revamp-translation`
* owner: Jinho/JulesFiliot
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Moved to Q1 2027: [[web/status/2027q1-status-website|2027q1-status-website]].

Translate the Status website into the six or seven languages currently supported by the Status app, once the new copy and site structure from the UI revamp are in place.
Review the current state of website localization support and complete any missing implementation, since the site currently serves English only.
Provide an English base file for translation; the first translation pass will be prepared in-house following the app's translation rules, such as keeping specified terms in English and keeping string lengths comparable so the UI does not break.
Translations will be reviewed internally, with Jinho proofreading Korean, and users will be invited to suggest improvements on GitHub.

#### Deliverables

- Working localization support on the website, with an English base file for translation.
- Translated content for the languages supported by the Status app, with internal review notes.
- Desktop and mobile QA of translated pages for layout and string-length issues.
- A visible link inviting community translation feedback on GitHub.

### Ad hoc features

* fully qualified name: `ift-ts:web:status:2026q4-status-website:ad-hoc-features`
* owner: Jules
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/15

#### Description

Implement prioritized new Status website features requested during Q4, including new pages, marketing experiences, blog features, or integrations as requirements become clear.
Capture requests, agree scope and acceptance criteria with stakeholders, and schedule delivery according to priority and capacity.
Create dedicated roadmap tasks when a request grows into a substantial project.

#### Deliverables

- Scoped feature issues with acceptance criteria and stakeholder requirements.
- PRs and released features with validation or stakeholder review results.
- [status-im/status-web#1349](https://github.com/status-im/status-web/issues/1349) [Status app website] add support for Status app message links
- [status-im/status-web#1352](https://github.com/status-im/status-web/pull/1352) feat(status.app): support message links
- [feat(status.app): claim new iOS deep link paths in the AASA file](https://github.com/status-im/status-web/pull/1424)
- [chore(status.app): remove Status Connector from the website](https://github.com/status-im/status-web/pull/1430)
- Unpublished the Status Wallet Connector extension from the Chrome Web Store.
