---
title: Web Maintenance & Support
tags:
  - "2026q4"
  - "web"
  - "ift"
draft: false
description: Maintain shared Web tooling, dependencies, and deployment workflows across the team's repositories.
---

`ift-ts:web:ift:2026q4-maintenance`

## Description

Continue recurring Web maintenance from Q3, focusing on common tooling and workflows used by the team's websites.
Keep shared dependencies, CI, preview deployments, and hosting integrations reliable.
Triage incoming requests with the team and track scope, priorities, and follow-up ownership.
Record site-specific upkeep and implementation under [[web/logos/2026q4-logos-website|Logos Website]], [[web/status/2026q4-status-website|Status Website]], [[web/status/2026q4-status-wallet-extension|Status Wallet Extension]], or [[web/ift/2026q4-admin-acid|Logos Admin]], with shared changes tracked here once.
Shared AI workflow tooling is tracked separately under [[web/ift/2026q4-ai-tooling|AI Tooling]].

## Task List

### Maintenance

* fully qualified name: `ift-ts:web:ift:2026q4-maintenance:maintenance`
* owner: Jinho/JulesFiliot
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/29

#### Description

Maintain common build tools, shared dependencies, CI checks, preview deployments, and hosting workflows.
Resolve shared infrastructure or tooling failures, coordinate with Infra where needed, and document changes that affect website development or releases.

#### Deliverables
- [status-im/nimbus-site#180](https://github.com/status-im/nimbus-site/pull/180) fix: point shared footer links at Logos technology stack
- [keycard-tech/keycard-website#266](https://github.com/keycard-tech/keycard-website/pull/266) chore: update Node.js to 24
- [acid-info/free.technology#23](https://github.com/acid-info/free.technology/pull/23) fix: update team member to Dr. Martin Strobl
- [acid-info/admin-acid.logos.co#76](https://github.com/acid-info/admin-acid.logos.co/pull/76) fix(redis): lazily create client to avoid connecting at build
- [Status app Korean translation](https://docs.google.com/document/d/101OBvvoprtp5I5GXFf5hBLrsvSV8R5YShX3smgnQbhE/edit?tab=t.qso6thz9xpc3)
- [Status app store French translation — Apple doc](https://docs.google.com/document/d/199SNFI-fFA4pTaG8Xp-y26um6HAQf42mcp8PFB08CwQ/edit?tab=t.tkqt8nea3kvv)
- [Status app store French translation — Google Play doc](https://docs.google.com/document/d/199SNFI-fFA4pTaG8Xp-y26um6HAQf42mcp8PFB08CwQ/edit?tab=t.ghept0o2oy0u)
- [status-im/infra-sites#175](https://github.com/status-im/infra-sites/issues/175) Request a security-patched MediaWiki test instance for the Logos wiki, including the PHP RCE patches disclosed on 21 October
- Translated Status mobile app advertising content into French for Volo ([translation sheet](https://docs.google.com/spreadsheets/d/1WyA7Zhl552E51EPxVjzt731NuPIqN1_ZnW6VHC1MLbs/edit?gid=19218066#gid=19218066)).
- [acid-info/admin-acid.logos.co#106](https://github.com/acid-info/admin-acid.logos.co/issues/106) fix(security): resolve pnpm audit and Prettier failures in Security Audit
- [acid-info/admin-acid.logos.co#107](https://github.com/acid-info/admin-acid.logos.co/pull/107) fix(security): resolve pnpm audit and Prettier failures
- Restored logos.co, status.app, free.technology and roadmap.logos.co with Infra using Vercel.
- Hosted a backup of [Logos documentation](https://docs.logos.co/) from [logos-co/logos-docs](https://github.com/logos-co/logos-docs) on Vercel ([recovery thread](https://discord.com/channels/973324189794697286/1570085619286417601/1570492002842185961)).
- Hosted a backup of the [Nimbus website](https://nimbus.team/) from [status-im/nimbus-site](https://github.com/status-im/nimbus-site) on Vercel ([recovery thread](https://discord.com/channels/973324189794697286/1570085619286417601/1570772765449912361)).
- [Web team weekly report](https://github.com/acid-info/web-weekly/issues/1)
- [docs(funnel): document the logos-web contract](https://github.com/acid-info/admin-acid.logos.co/pull/110)
- [fix(security): update Node to 24.22.3](https://github.com/acid-info/admin-acid.logos.co/pull/112)
- [fix(status-js): cap decompressed share-link data size](https://github.com/status-im/status-web/pull/1372)
- [fix(status-js): skip messages with malformed signatures](https://github.com/status-im/status-web/pull/1374)
- Built and deployed the Freequencies website in Portuguese and English: [Commit](https://github.com/acid-info/freequencies-web/commit/d060b76e6a61df0ec22b8d397a769a6b5bd739d7), [Landing page](https://freequencies-web.vercel.app/), [English](https://freequencies-web.vercel.app/en)
- Updated the team section and services section at [free.technology](https://free.technology/): [Commit](https://github.com/acid-info/free.technology/commit/36c3bcfb380443b7e34a0699bf208d5cb6249a2a)
- Updated Vercel environment variables for [Keycard documentation](https://docs.keycard.tech/).
- [logos-co/logos-docs#636](https://github.com/logos-co/logos-docs/pull/636) chore(analytics): move umami to analytic.logos.co
- [Improved Freequencies technical SEO with production indexing, preview noindex, language alternates, localised metadata, social cards and structured data](https://github.com/acid-info/freequencies-web/pull/1)
- [feat(route-access): probe admin-acid public and gated routes](https://github.com/acid-info/ift-pulse/pull/12)
- [feat(route-access): alert on blocked and exposed routes](https://github.com/acid-info/ift-pulse/pull/13)
- [feat(route-access): show route access on the dashboard](https://github.com/acid-info/ift-pulse/pull/14)
- Restored roadmap.vac.dev, cms.logos.co, psc.logos.co and ps.logos.co with Infra.
- Shut down guide.logos.co, peripatos.free.technology and assembly.logos.co with Infra.
- [ci(release): publish with npm trusted publishing](https://github.com/acid-info/logos-docusaurus-plugins/pull/320)
- [fix(ci): declare typescript in packages that build with tsc](https://github.com/acid-info/logos-docusaurus-plugins/pull/321)
- [fix(logos-docusaurus-theme): read the admin-acid subscribe response](https://github.com/acid-info/logos-docusaurus-plugins/pull/319)
- [chore: release v1.0.4](https://github.com/acid-info/logos-docusaurus-plugins/pull/324)
- [fix(newsletter): read the admin-acid subscribe response](https://github.com/status-im/nimbus-site/pull/182)
- [docs: update service units and spec links](https://github.com/iftech/research.logos.co/pull/214)
- Published lip.logos.co and fixed its build issues.
- Released v1.0.4 of eight logos-docusaurus-plugins packages with the newsletter form fix.
- Updated [Freequencies](https://freequencies-web.vercel.app/) event and archive content: [content commit](https://github.com/acid-info/freequencies-web/commit/748cf9e9359a985fb1991899c2619ffc34f00f4a)
- [Update Freequencies site content and artist imagery](https://github.com/acid-info/freequencies-web/commit/29c0ec86e643db133a553364e259b2982c48e78f)
- [Update Freequencies responsive layouts](https://github.com/acid-info/freequencies-web/commit/f764a5a07c7a7a1c24a96c3f47d10ff93e01c05a)
- [Add the Freequencies language dropdown](https://github.com/acid-info/freequencies-web/commit/c365d84d716c96eaa8d7e0b5627dc23e253639d0)
- Updated the [Logos Research forum welcome post](https://forum.research.logos.co/t/welcome-to-logos-research/7), category names, logo and site title.
- [chore(ci): replace the Vercel deploy workflow with native Git deploys](https://github.com/status-im/status-web/pull/1440)
- [fix(ci): skip Vercel preview builds for develop merged into a branch](https://github.com/status-im/status-web/pull/1433)
- [docs(web): add Q1 2027 Logos website roadmap from the Eco Dev team](https://github.com/iftech/roadmap/pull/580)
- [Proposed an agentic workflow using Hermes or Paperclip](https://github.com/acid-info/web-weekly/issues/5)
- [Proposed a tech community support program modeled on the Forward Deployed Engineer model](https://github.com/acid-info/web-weekly/issues/6)
- [Restored IFT Pulse email alerts by updating SMTP credentials and closed the issue after agreeing to defer Discord alerts](https://github.com/acid-info/ift-pulse/issues/10)
- [Updated Freequencies canonical URLs, language alternates, sitemap and social metadata to use `freequencies.xyz`. The new domain is still awaiting public DNS](https://github.com/acid-info/freequencies-web/pull/2)
- [docs(web): update Q1 2027 web dev requests](https://github.com/iftech/roadmap/pull/581)
