---
title: Admin Acid
tags:
  - "2026q4"
  - "web"
  - "ift"
draft: false
description: Maintain the Logos admin dashboard -- Notion infrastructure, Notion-linked emailing, and ad hoc requests from operators.
---

`ift-ts:web:ift:2026q4-admin-acid`

## Description

[admin-acid.logos.co](https://admin-acid.logos.co/) ([acid-info/admin-acid.logos.co](https://github.com/acid-info/admin-acid.logos.co)) is the internal admin dashboard behind the BD funnel, newsletters, calendar, and contributor data.
Q4 keeps the two surfaces that operators depend on daily working: the Notion integration layer (client, data sources, webhooks, block rendering, file uploads) and the emailing features built on top of it (auto-reply templates, funnel profile emails, internal notification templates, one-pager delivery).
The funnel and email lineage is recorded in [[web/logos/2026q3-logos-crm|Logos CRM]]; this commitment covers upkeep and incoming requests rather than new CRM scope.
Work arrives from operators and stakeholders during the quarter, so scope is agreed per request and tracked in repository issues.

## Task List

### Notion infrastructure maintenance

* fully qualified name: `ift-ts:web:ift:2026q4-admin-acid:notion-infrastructure`
* owner: JulesFiliot
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/21

#### Description

Keep the Notion integration layer working as the Notion API, the workspace schema, and operator usage change.
Covers the Notion client and authentication, data source and database queries, incoming Notion webhooks and automations, block rendering, and file uploads.
Absorb Notion API version bumps and deprecations, repair syncs that drift when operators rename or restructure properties, and harden error handling and logging so failures surface instead of silently dropping records.

#### Deliverables

- PRs in [acid-info/admin-acid.logos.co](https://github.com/acid-info/admin-acid.logos.co) updating the Notion client, data source queries, webhook handling, and file uploads.
- Verified fixes for broken Notion syncs and automations, with tracked issues and resolution notes.
- Operator documentation for Notion property and database changes that require a code or configuration update.

### Notion-linked emailing features

* fully qualified name: `ift-ts:web:ift:2026q4-admin-acid:notion-emailing`
* owner: JulesFiliot
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/21

#### Description

Maintain and extend the emailing features driven by Notion records and automations: endpoint-based auto-reply templates for form submissions, funnel profile emails, internal notification templates with per-template recipients, one-pager delivery, and Ghost newsletter subscription flows.
Keep template editing usable for non-engineers, keep merge fields in step with the Notion schema, and keep delivery observable through MailGun message ids and structured logs.
Ship the template and trigger changes stakeholders request during the quarter, and fix delivery failures, bounces, and mis-addressed sends.

#### Deliverables
- [acid-info/admin-acid.logos.co#78](https://github.com/acid-info/admin-acid.logos.co/pull/78) feat(editor): font size and color selectors, missing basics
- [acid-info/admin-acid.logos.co#84](https://github.com/acid-info/admin-acid.logos.co/pull/84) fix(ghost): quote email in member lookup filter
- Archived newsletters that had never been published to.
- Merged the old “Logos” newsletter subscribers into “Logos Newsletter” and archived the old newsletter.
- Fixed an unreachable production Ghost API that broke newsletter subscriptions and other Ghost interactions ([incident thread](https://discord.com/channels/973324189794697286/1561775092537626717/1561775096060842067)).
- [feat(email-templates): add export route](https://github.com/acid-info/admin-acid.logos.co/pull/137)
- [feat(email-templates): add snapshot writer and restore script](https://github.com/acid-info/admin-acid.logos.co/pull/138)
- [ci(email-templates): back up email templates nightly](https://github.com/acid-info/admin-acid.logos.co/pull/139)
- [ci(nightly): split template backup age math for semgrep](https://github.com/acid-info/admin-acid.logos.co/pull/142)
- [chore(forms): remove the unused take-action route](https://github.com/acid-info/admin-acid.logos.co/pull/147)
- [feat(newsletters): verify hCaptcha on subscribe](https://github.com/acid-info/admin-acid.logos.co/pull/150)
- [fix(cors): allow nimbus.team origin](https://github.com/acid-info/admin-acid.logos.co/pull/155)
- Restored welcome emails for Logos Newsletter and Regional Newsletter signups in [newsletter auto-replies](https://admin-acid.logos.co/forms/auto-reply).
- [fix(newsletters): restore the nimbus.team signup](https://github.com/acid-info/admin-acid.logos.co/issues/151)
- Restored nimbus.team newsletter signups after Infra fixed the admin-acid production image build.
- Activated the nightly email-template backup in production using the [template export endpoint](https://admin-acid.logos.co/api/email-templates/export).
- Enabled Marina's welcome email for [Node Programme](https://logos.co/node-programme) newsletter signups through the [auto-reply templates](https://admin-acid.logos.co/forms/auto-reply), and tested it in production.

### Ad hoc requests

* fully qualified name: `ift-ts:web:ift:2026q4-admin-acid:ad-hoc-requests`
* owner: Jinho/JulesFiliot
* status: done
* start-date: 2026/10/01
* end-date: 2026/10/20

#### Description

Handle requests that reach the admin dashboard during Q4 outside the two maintenance tracks above: new dashboard views, calendar and contributor data changes, newsletter operations, access and configuration changes, and small features asked for by People Ops, Ecodev, or BD.
Capture each request as an issue, agree scope and acceptance criteria with the requester, and schedule delivery by priority and capacity.
Create a dedicated roadmap task when a request grows into a substantial project.

#### Deliverables
- [acid-info/admin-acid.logos.co#75](https://github.com/acid-info/admin-acid.logos.co/pull/75) chore: remove contribute portal (contributors, leaderboards, proposals)
- [logos-co/logos-web#220](https://github.com/logos-co/logos-web/issues/220) Local events Newsletter
- [acid-info/admin-acid.logos.co#79](https://github.com/acid-info/admin-acid.logos.co/pull/79) feat(local-events): city labels on Regional signups and backfill
- [acid-info/admin-acid.logos.co#82](https://github.com/acid-info/admin-acid.logos.co/pull/82) feat(local-events): email new Luma events to city subscribers via Ghost
- [acid-info/admin-acid.logos.co#81](https://github.com/acid-info/admin-acid.logos.co/issues/81) feat(newsletters): only subscribe real cities to the Regional Newsletter
- [acid-info/admin-acid.logos.co#86](https://github.com/acid-info/admin-acid.logos.co/pull/86) feat(newsletters): only subscribe real cities to the Regional Newsletter
- [acid-info/admin-acid.logos.co#89](https://github.com/acid-info/admin-acid.logos.co/pull/89) fix(local-events): paginate Ghost labels and newsletters
- [acid-info/admin-acid.logos.co#97](https://github.com/acid-info/admin-acid.logos.co/pull/97) Added the museum exhibit submission API with validated email delivery, request limits and origin checks
- [acid-info/admin-acid.logos.co#99](https://github.com/acid-info/admin-acid.logos.co/pull/99) Allowed Logos web Vercel preview origins for museum submissions, with hostname validation and regression coverage
- [acid-info/admin-acid.logos.co#95](https://github.com/acid-info/admin-acid.logos.co/pull/95) feat(local-events): add copy list emailed for every event
- [acid-info/admin-acid.logos.co#92](https://github.com/acid-info/admin-acid.logos.co/pull/92) docs(repo): split docs into README, AGENTS.md and docs/- #92
- [acid-info/admin-acid.logos.co#90](https://github.com/acid-info/admin-acid.logos.co/pull/90) security: harden application and add daily/weekly audits
- [acid-info/admin-acid.logos.co#104](https://github.com/acid-info/admin-acid.logos.co/pull/104) Fixed the admin container startup when the new proxy setting is absent
- [acid-info/admin-acid.logos.co#100](https://github.com/acid-info/admin-acid.logos.co/issues/100) fix(cities): fold city districts into their city in the GeoNames index
- [acid-info/admin-acid.logos.co#101](https://github.com/acid-info/admin-acid.logos.co/pull/101) fix(cities): fold city districts into their city
- Tested every admin-acid feature after the security-hardening merge and confirmed readiness for production.
- Refreshed the admin-acid tokens.
- Restored `admin-acid.logos.co`, the newsletter and auto-reply email backend.
- [acid-info/admin-acid.logos.co#111](https://github.com/acid-info/admin-acid.logos.co/issues/111) logos-web:  Security scan report 18 Nov. 2026
- [acid-info/admin-acid.logos.co#114](https://github.com/acid-info/admin-acid.logos.co/pull/114) test: group suites and add pnpm test
- [acid-info/admin-acid.logos.co#115](https://github.com/acid-info/admin-acid.logos.co/pull/115) ci: run lint, tests and integration as separate checks
- [acid-info/admin-acid.logos.co#116](https://github.com/acid-info/admin-acid.logos.co/pull/116) ci: add nightly and weekly checks with failure issues
- [acid-info/admin-acid.logos.co#117](https://github.com/acid-info/admin-acid.logos.co/pull/117) test: report coverage and gate changed lines
- [acid-info/admin-acid.logos.co#120](https://github.com/acid-info/admin-acid.logos.co/pull/120) test(api): split backend suite, check auth per method and public contracts
- [acid-info/admin-acid.logos.co#121](https://github.com/acid-info/admin-acid.logos.co/pull/121) test: cover email rendering, filters and webhook parsing
- [acid-info/admin-acid.logos.co#122](https://github.com/acid-info/admin-acid.logos.co/pull/122) test: cover job polling and table editing hooks
- [acid-info/admin-acid.logos.co#123](https://github.com/acid-info/admin-acid.logos.co/pull/123) test: run route handlers and database code against Postgres
- [acid-info/admin-acid.logos.co#124](https://github.com/acid-info/admin-acid.logos.co/pull/124) test(api): collect server coverage in the nightly run
- [acid-info/admin-acid.logos.co#125](https://github.com/acid-info/admin-acid.logos.co/pull/125) test(e2e): add nightly Playwright flows
- [acid-info/admin-acid.logos.co#126](https://github.com/acid-info/admin-acid.logos.co/pull/126) test: add weekly flake detection and mutation testing
- [acid-info/admin-acid.logos.co#127](https://github.com/acid-info/admin-acid.logos.co/pull/127) test: cover the newsletter queue, Ghost services and local events dispatch
- Shipped the Admin Acid test-suite rework with separate CI checks, nightly runs and line coverage increased from 17% to 62%.
- [Added authenticated calendar feed access to full event notes and audience metrics while keeping anonymous responses limited to existing public fields](https://github.com/acid-info/admin-acid.logos.co/pull/133)
- [admin-acid.logos.co #134](https://github.com/acid-info/admin-acid.logos.co/pull/134) Documentation updates
- [admin-acid.logos.co #141](https://github.com/acid-info/admin-acid.logos.co/pull/141) Documentation updates
- [admin-acid.logos.co #146](https://github.com/acid-info/admin-acid.logos.co/pull/146) Documentation updates
- [LW-21 media image rewriting](https://github.com/acid-info/admin-acid.logos.co/issues/136)
- [November 24 security checklist](https://github.com/acid-info/admin-acid.logos.co/issues/131)
- [fix(admin-acid.logos.co): bypass oauth on public API routes](https://github.com/status-im/infra-sites/issues/178)
- [fix(runtime): update Node to 24.23.0 and patch Alpine CVEs](https://github.com/acid-info/admin-acid.logos.co/pull/144)
- [fix(redis): pin 8.2.11 and renew advisory review](https://github.com/acid-info/admin-acid.logos.co/pull/145)
- [Admin Acid documentation sync](https://github.com/acid-info/admin-acid.logos.co/pull/152)
- [December Logos security scan: fixes and remaining follow-ups](https://github.com/acid-info/admin-acid.logos.co/issues/153)
- [chore(admin-acid): add and update environment variables](https://github.com/status-im/infra-sites/issues/187)
- [fix(deps): patch next, glob and minimatch advisories](https://github.com/acid-info/admin-acid.logos.co/pull/143)
- [fix(redis): pin 8.2.13 and renew advisory review](https://github.com/acid-info/admin-acid.logos.co/pull/156)
- [ci(image-scan): scan only when image inputs change](https://github.com/acid-info/admin-acid.logos.co/pull/157)
- Fixed local events after correcting the Luma API key with new Infra environment variables.
- Reconciled the November Logos security checklist and documented completed fixes and remaining follow-ups in the December scan.
- [fix(local-events): keep editor line breaks and link to the Ghost admin](https://github.com/acid-info/admin-acid.logos.co/pull/160)
- [fix(local-events): make the tag pattern parseable by Semgrep](https://github.com/acid-info/admin-acid.logos.co/pull/163)
- [fix(runtime): update Node to 24.24.0 and drop apk upgrade](https://github.com/acid-info/admin-acid.logos.co/pull/162)
- [fix(deps): update semver for GHSA-rfgr-cjwv-66j6](https://github.com/acid-info/admin-acid.logos.co/pull/164)
- [fix(security): ignore unreachable Redis busybox CVEs until 2027-01-08](https://github.com/acid-info/admin-acid.logos.co/pull/165)
- [fix(rate-limit): key client quotas on X-Real-IP](https://github.com/acid-info/admin-acid.logos.co/pull/167)
- [fix(auth): key login quotas on the signed-in user](https://github.com/acid-info/admin-acid.logos.co/pull/168)
