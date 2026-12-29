---
title: Logos Website
tags:
  - "2026q4"
  - "web"
  - "logos"
draft: false
description: Maintain the Logos website, deliver Comms-requested landing pages and campaign experiences, and implement prioritized ad hoc features.
---

`ift-ts:web:logos:2026q4-logos-website`

## Description

Continue supporting the Logos website in Q4 through recurring upkeep, fixes and improvements to existing functionality, and delivery of new features requested during the quarter.
Build on the pages, release information, forms, and newsletter flows delivered in Q3.
Deliver the Q4 landing pages and campaign experiences requested by the Logos Comms team, including the Node Program, Basecamp, RFP and Lambda Prize, Parallel Societies, Thesis Phase 3, and End of Year Recap work.
Select concrete work with stakeholders as needs arise and record the scope and acceptance criteria in linked issues.

## Task List

### Maintenance

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:maintenance`
- owner: Jinho/JulesFiliot
- status: done
- start-date: 2026/10/01
- end-date: 2026/12/29

#### Description

Keep the Logos website and its existing integrations working as dependencies, content, and releases change.
Handle recurring content updates requested by the Comms team, including testnet updates, legal page changes, homepage message testing, and image replacements.
Maintain site-specific dependencies and configuration, release and download links, forms, newsletter flows, and deployment health.
Investigate production failures and ship necessary hotfixes, coordinating shared tooling changes with the Web maintenance commitment.

#### Deliverables
- [logos-co/logos-web#193](https://github.com/logos-co/logos-web/pull/193) feat(web): testnet v0.3 launch content updates
- [logos-co/logos-web#203](https://github.com/logos-co/logos-web/pull/203) feat(web): testnet v0.3 legal pages and links
- [logos-co/logos-web#205](https://github.com/logos-co/logos-web/pull/205) fix: update Basecamp platform downloads to 0.3.1
- [logos-co/logos-web#184](https://github.com/logos-co/logos-web/pull/184) Publish the site from the CMS
- [logos-co/logos-web#189](https://github.com/logos-co/logos-web/issues/189) Repo is 2.5 GB because build output is committed to deploy branches
- [status-im/infra-sites#171](https://github.com/status-im/infra-sites/issues/171) chore(logos.co): drop git history from deploy-* branches on each build
- [logos-co/logos-web#191](https://github.com/logos-co/logos-web/pull/191) chore(web): remove unused about mountain video
- [logos-co/logos-web#206](https://github.com/logos-co/logos-web/pull/206) fix(web): improve Basecamp downloads and installation guidance
- [logos-co/logos-web#207](https://github.com/logos-co/logos-web/pull/207) docs(web): require published Basecamp assets before URL switches
- [logos-co/logos-web#209](https://github.com/logos-co/logos-web/pull/209) fix(web): prioritise Basecamp installation CTA
- [logos-co/logos-web#216](https://github.com/logos-co/logos-web/pull/216) fix(web): refresh Basecamp downloads on every build
- [logos-co/logos-web#211](https://github.com/logos-co/logos-web/pull/211) fix: restore CMS publishing with deployed Jenkins jobs
- [logos-co/logos-web#214](https://github.com/logos-co/logos-web/pull/214) fix: use absolute Jenkins artifact permission path
- [logos-co/logos-web#215](https://github.com/logos-co/logos-web/pull/215) feat: publish sites from CMS through the GitHub App
- [logos-co/logos-web#218](https://github.com/logos-co/logos-web/pull/218) fix(web): remove chevrons from PriFi hero labels
- [logos-co/logos-web#221](https://github.com/logos-co/logos-web/pull/221) chore(web): update activist builder copy
- [logos-co/logos-web#217](https://github.com/logos-co/logos-web/pull/217) fix(deps): patch next, payload and sharp security advisories
- [logos-co/logos-web#222](https://github.com/logos-co/logos-web/pull/222) fix(web): update PriFi article resources
- [logos-co/logos-web#235](https://github.com/logos-co/logos-web/pull/235) fix(web): UK Debt signup posts to dead API route
- [logos-co/logos-web#247](https://github.com/logos-co/logos-web/pull/247) fix(ci): refresh deployment ref before publishing
- [logos-co/logos-web#237](https://github.com/logos-co/logos-web/pull/237) chore: prepare offline OSS Scanner build
- [logos-co/logos-web#251](https://github.com/logos-co/logos-web/pull/251) fix(web): fall back to article cover for invalid OG images
- [logos-co/logos-web#260](https://github.com/logos-co/logos-web/pull/260) fix(web): align Basecamp copy across public pages
- [logos-co/logos-web#257](https://github.com/logos-co/logos-web/issues/257) Website copy update part II
- [logos-co/logos-web#258](https://github.com/logos-co/logos-web/pull/258) chore(web): update hacktivist copy
- Reconciled develop and production branch histories after the Waku promotion ([commit](https://github.com/logos-co/logos-web/commit/39fb67d9f99c62d0faa047deef33764253cae9ad)).
- [logos-co/logos-web#271](https://github.com/logos-co/logos-web/pull/271) fix(cms): verify content PRs before saving and merging
- [logos-co/logos-web#276](https://github.com/logos-co/logos-web/pull/276) fix(cms): restrict user management to administrators
- [logos-co/logos-web#196](https://github.com/logos-co/logos-web/pull/196) fix(web): point design-systems footer sample at Logos technology stack
- [acid-info/security-checks#2](https://github.com/acid-info/security-checks/issues/2) Created the Logos security audit tracking issue with 14 findings and a remediation checklist
- [logos-co/logos-web#278](https://github.com/logos-co/logos-web/pull/278) fix(web): isolate interactive embeds from the site origin
- Fixed the missing news.logos.co unsubscribe popup by updating the Ghost theme script URLs ([discussion](https://discord.com/channels/973324189794697286/1564602718864281640/1566793496386347130))
- [logos-co/logos-web#302](https://github.com/logos-co/logos-web/pull/302) fix(funnel): add reversible outage recovery
- [logos-co/logos-web#303](https://github.com/logos-co/logos-web/pull/303) fix(web): keep SEO URLs on logos.co
- [logos-co/logos-web#299](https://github.com/logos-co/logos-web/pull/299) docs(repo): sync docs with develop (up to 9b3c95f)
- [logos-co/logos-web#301](https://github.com/logos-co/logos-web/pull/301) docs(repo): sync docs with develop (up to bd832e5)
- [logos-co/logos-web#304](https://github.com/logos-co/logos-web/pull/304) docs(repo): sync docs with develop (up to 0d5ff1f)
- [logos-co/logos-web#289](https://github.com/logos-co/logos-web/pull/289) fix(cms): block SVG uploads and publishing
- [logos-co/logos-web#291](https://github.com/logos-co/logos-web/pull/291) fix(web): sanitise forum reply HTML
- [logos-co/logos-web#292](https://github.com/logos-co/logos-web/pull/292) fix(api): require hCaptcha configuration in deployments
- [logos-co/logos-web#287](https://github.com/logos-co/logos-web/pull/287) fix(web): wrap embed text that overflows the frame
- [logos-co/logos-web#293](https://github.com/logos-co/logos-web/pull/293) fix(api): forward only steward form fields to n8n
- [logos-co/logos-web#297](https://github.com/logos-co/logos-web/pull/297) fix(cms): require PAYLOAD_SECRET outside production
- [logos-co/logos-web#298](https://github.com/logos-co/logos-web/pull/298) fix(logos-demos): validate chain search ids before calling the node
- [Keep web builds running when Active Circles is unavailable](https://github.com/logos-co/logos-web/pull/317)
- [fix(web): show share images on Vercel previews](https://github.com/logos-co/logos-web/pull/321)
- [fix(web): restore manifesto PGP link](https://github.com/logos-co/logos-web/pull/341)
- [docs(repo): sync docs with develop (up to 1f8325c)](https://github.com/logos-co/logos-web/pull/308)
- [docs(repo): sync docs with develop (up to 2f559d1)](https://github.com/logos-co/logos-web/pull/319)
- [docs(repo): sync docs with develop (up to 90b1c4e)](https://github.com/logos-co/logos-web/pull/322)
- [ci(vercel): skip builds of unaffected apps](https://github.com/logos-co/logos-web/pull/324)
- [ci(vercel): skip deploy-* and docs sync branches](https://github.com/logos-co/logos-web/pull/323)
- [perf(web): cache zine renders and commit AVIF pages](https://github.com/logos-co/logos-web/pull/329)
- [perf(web): run pre-build asset steps in parallel](https://github.com/logos-co/logos-web/pull/331)
- [feat(web): fall back to committed snapshots on content fetch failure](https://github.com/logos-co/logos-web/pull/310)
- [fix(web): self-host Google fonts to stop flaky builds](https://github.com/logos-co/logos-web/pull/326)
- [perf(web): fail stalled media downloads fast](https://github.com/logos-co/logos-web/pull/332)
- [docs(funnel): keep admin-acid details to the api contract](https://github.com/logos-co/logos-web/pull/333)
- [fix(web): Railgun button arrow consistency](https://github.com/logos-co/logos-web/pull/337)
- Restored `cms-press.logos.co`, the article publishing backend.
- [logos-co/logos-web#342](https://github.com/logos-co/logos-web/pull/342) Fix Markdown front matter parsing
- [logos-co/logos-web#343](https://github.com/logos-co/logos-web/pull/343) Sanitise media rich text
- [logos-co/logos-web#377](https://github.com/logos-co/logos-web/pull/377) fix(web): build media calendars from event snapshots
- [logos-co/logos-web#378](https://github.com/logos-co/logos-web/pull/378) chore(web): refresh published press backup snapshot
- [logos-co/logos-web#380](https://github.com/logos-co/logos-web/pull/380) feat(web): highlight syntax in media code blocks
- [logos-co/logos-web#376](https://github.com/logos-co/logos-web/pull/376) fix(web): correct propose a circle button spelling
- [logos-co/logos-web#346](https://github.com/logos-co/logos-web/pull/346) docs(repo): sync docs with develop (up to adc41b5)
- [logos-co/logos-web#356](https://github.com/logos-co/logos-web/pull/356) docs(repo): sync docs with develop (up to 4e015f4)
- [logos-co/logos-web#345](https://github.com/logos-co/logos-web/pull/345) chore(analytics): move umami to analytic.logos.co
- [logos-co/logos-web#352](https://github.com/logos-co/logos-web/pull/352) fix(cms): restrict credentialed requests to the CMS origin
- [logos-co/logos-web#364](https://github.com/logos-co/logos-web/pull/364) fix(cms): require a session to read content and hide health details
- [logos-co/logos-web#351](https://github.com/logos-co/logos-web/pull/351) fix(web): restrict Strapi HTML file downloads
- [logos-co/logos-web#361](https://github.com/logos-co/logos-web/pull/361) fix(web): harden Strapi slugs, Field Guide HTML and author data
- [logos-co/logos-web#355](https://github.com/logos-co/logos-web/pull/355) fix(logos-crm): require a shared access token
- [logos-co/logos-web#350](https://github.com/logos-co/logos-web/pull/350) fix(logos-demos): harden message handling and proxy limits
- [logos-co/logos-web#363](https://github.com/logos-co/logos-web/pull/363) chore(repo): security follow-ups
- [logos-co/logos-web#354](https://github.com/logos-co/logos-web/pull/354) fix(api): validate funnel ids and bind hCaptcha tokens
- [Update Testnet legal pages and FAQs for v0.4](https://github.com/logos-co/logos-web/pull/381)
- [Restore Testnet v0.4 website updates](https://github.com/logos-co/logos-web/pull/382)
- [Fix Basecamp downloads for 0.4.0](https://github.com/logos-co/logos-web/pull/388)
- [feat(web): report content sync for each production deployment](https://github.com/logos-co/logos-web/pull/389)
- [ci: report content warnings on pull requests](https://github.com/logos-co/logos-web/pull/390)
- [fix(web): import calendar snapshots from the admin dashboard](https://github.com/logos-co/logos-web/pull/391)
- [fix(web): preserve alt text and titles when rewriting media images](https://github.com/logos-co/logos-web/pull/395)
- [fix(cms): publish live without a staging build](https://github.com/logos-co/logos-web/pull/398)
- [fix(web): add a reversible Logos newsletter signup route](https://github.com/logos-co/logos-web/pull/400)
- [Use static city data in the footer and Connect forms](https://github.com/logos-co/logos-web/pull/406)
- [Balance mobile footer link spacing](https://github.com/logos-co/logos-web/pull/407)
- [fix(deps): patch Next.js and Payload undici](https://github.com/logos-co/logos-web/pull/408)
- [docs(repo): sync docs with develop (up to 31c5b78)](https://github.com/logos-co/logos-web/pull/399)
- [fix(cms): authorise content workflow merges and promotion](https://github.com/logos-co/logos-web/pull/353)
- [perf(web): keep media image cache in node_modules](https://github.com/logos-co/logos-web/pull/384)
- [perf(web): derive same-author articles from the article list](https://github.com/logos-co/logos-web/pull/385)
- [perf(web): build pages from the media script's CMS read](https://github.com/logos-co/logos-web/pull/387)
- [chore(repo): remove the logos-crm and logos-demos apps](https://github.com/logos-co/logos-web/pull/393)
- Rotated the Logos CMS GitHub app secret keys with Jakub.
- [fix(web): replace retired Discord invites in press content](https://github.com/logos-co/logos-web/pull/416)
- [fix: update roadmap Discord invite](https://github.com/logos-co/roadmap/pull/631)
- [docs: remove outdated documentation files](https://github.com/logos-co/logos-web/pull/418)
- [docs(repo): sync docs with develop (up to fab6516)](https://github.com/logos-co/logos-web/pull/413)
- [docs(repo): sync docs with develop (up to 9091d7e)](https://github.com/logos-co/logos-web/pull/419)
- [chore(e2e): bump the playwright group across 1 directory with 2 updates](https://github.com/logos-co/logos-web/pull/409)
- [fix(cms): scope GitHub App tokens and gate production actions](https://github.com/logos-co/logos-web/pull/426)
- [fix(web): serve crisp PriFi supply chain illustrations](https://github.com/logos-co/logos-web/pull/411)
- [fix(web): restore admin-acid newsletter signups](https://github.com/logos-co/logos-web/pull/412)
- [chore(web): remove the funnel manual location flag](https://github.com/logos-co/logos-web/pull/414)
- [fix(ci): run Playwright reviewers on pull_request](https://github.com/logos-co/logos-web/pull/420)
- [fix(web): subscribe UK Debt signups to the Logos newsletter](https://github.com/logos-co/logos-web/pull/537)
- [fix(web): block cross-origin use of zine PDFs and media](https://github.com/logos-co/logos-web/pull/533)
- [fix(package): rename project to logos-web in package.json](https://github.com/logos-co/logos-web/pull/527)
- [fix(content): point misrouted docs and sample app links at the right pages](https://github.com/logos-co/logos-web/pull/484)
- [fix(content): update the node content for testnet v0.4](https://github.com/logos-co/logos-web/pull/483)
- [Working with the Infra team regarding object storage and a CDN to move Logos and Status images and videos out of Git and reduce dependence on the CMS VM disk](https://github.com/status-im/infra-sites/issues/190)
- [chore(cms): move CMS media out of Git and the VM](https://github.com/logos-co/logos-web/issues/528)
- [docs(repo): sync docs with develop (up to 45051d7)](https://github.com/logos-co/logos-web/pull/535)
- Organized the [Logos zines Umami statistics](https://docs.google.com/spreadsheets/d/12P-NlTurMqs5U-5tZ2oh_jBYSeKp9C5ESoCZrUssOks/edit?usp=sharing) for Santi.
- Moved 6,914 UK Debt subscribers to the Logos newsletter, preserving the opt-out of 65 unsubscribed contacts.
- [fix(vercel): build the site when the CMS requests a deploy](https://github.com/logos-co/logos-web/pull/574)
- [fix(web): make the media feeds valid RSS and Atom](https://github.com/logos-co/logos-web/pull/577)
- [fix(web): tighten page titles, descriptions and social tags](https://github.com/logos-co/logos-web/pull/578)
- [fix(web): give the form pages a heading and clean up RFP bodies](https://github.com/logos-co/logos-web/pull/582)
- [feat(web): enrich structured data on media pages](https://github.com/logos-co/logos-web/pull/579)
- [feat(web): add structured data for FAQs, the book, zines and the glossary](https://github.com/logos-co/logos-web/pull/580)
- [fix(web): redirect legacy URLs at the edge and add llms.txt](https://github.com/logos-co/logos-web/pull/581)
- [docs(repo): sync docs with develop (up to c305f77)](https://github.com/logos-co/logos-web/pull/575)
- [fix(web): read the new lambda prize amount format](https://github.com/logos-co/logos-web/pull/568)
- Restored CMS-triggered Vercel builds and confirmed a successful [production publish](https://github.com/logos-co/logos-web/actions/runs/51358576192).

### Past Present Future: content update and migration

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:past-present-future`
- owner: Jinho
- status: done
- start-date: 2026/10/01
- end-date: 2026/12/15

#### Description

Continue the Past Present Future work with the Comms team following the Mike experience.
Turn agreed content updates into an implementation-ready plan, including copy, calls to action, journey changes, media, and supporting assets.
Migrate the approved experience and its assets into the existing `logos-web` repository so it can be maintained, deployed, and measured alongside the main Logos website.
Preserve working routes, responsive behaviour, Umami tracking, and event naming through the migration.

Coordinate with the agency when content, creative assets, interaction design, or technical handover requires their input.
Document ownership, dependencies, and acceptance criteria before work that crosses the Comms, agency, and web teams begins.

#### Deliverables

- A prioritised, approved content and asset update list for the post-Mike experience, with owners and acceptance criteria.
- Migration PRs in `logos-web` for the approved experience, routes, assets, responsive behaviour, and analytics integration.
- Desktop and mobile QA covering key journeys, calls to action, video presentation, and Umami event tracking.
- Agency handover and review notes for any work requiring external creative or technical collaboration.
- [logos-co/logos-web#194](https://github.com/logos-co/logos-web/pull/194) feat(web): add Amanda film to past-present-future
- [logos-co/logos-web#269](https://github.com/logos-co/logos-web/pull/269) feat(web): add Nedu to Life's Choices
- [logos-co/logos-web#344](https://github.com/logos-co/logos-web/pull/344) Add TomorrowMart to Past Present Future
- [logos-co/logos-web#348](https://github.com/logos-co/logos-web/pull/348) Update TomorrowMart's Morocco inflation rate
- Published [TomorrowMart](https://logos.co/past-present-future/tomorrowmart) with country/year controls, search, basket and receipt interactions, background video and social artwork.
- [feat: add community museum exhibits for December](https://github.com/logos-co/logos-web/pull/394)
- Published 10 December community exhibits with supplied images and curator credits, bringing the [Museum of Civil Liberties](https://logos.co/past-present-future/museum-of-civil-liberties) to 37 exhibits.

### Logos Zine

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:logos-zine`
- owner: Jinho
- status: done
- start-date: 2026/10/12
- end-date: 2026/12/29

#### Description

Deliver the initial Logos Zine page described in [logos-web#172](https://github.com/logos-co/logos-web/issues/172), at `logos.co/zine`.
The first release will list the available issue or issues and provide PDF downloads, while keeping the content structure flexible for future issues.
It will be responsive on desktop and mobile, but will not include a web-based reader in this phase.

Before implementation, collect the final PDF, approved copy and assets, and a design wireframe or reference sites from stakeholders.

#### Deliverables

- A responsive `logos.co/zine` page listing the current issue and supporting additional issues without a page redesign.
- A verified PDF download for each published issue.
- Final copy, PDF, assets, and design references documented before implementation.
- QA evidence for desktop and mobile presentation, issue links, and downloads.
- [logos-co/logos-web#233](https://github.com/logos-co/logos-web/pull/233) feat(web): add Logos zine catalogue and PDF readers
- [logos-co/logos-web#246](https://github.com/logos-co/logos-web/pull/246) fix(web): make zine generation independent of system fonts
- Published the [Logos zine catalogue and PDF readers](https://logos.co/zines).
- [logos-co/logos-web#254](https://github.com/logos-co/logos-web/pull/254) fix(web): update LAN 02 with corrected PDF
- [feat(web): add Local Area Network Issue 03](https://github.com/logos-co/logos-web/pull/415)
- Published the [December Local Area Network issue](https://logos.co/zines/lan-03) with all 24 pages, a searchable reader, table of contents and original print PDF.
- [fix(web): replace LAN 03 PDF with updated edition](https://github.com/logos-co/logos-web/pull/576)

### Node Program landing page

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:node-program-lp`
- owner: Jinho
- status: done
- start-date: 2026/10/01
- end-date: 2026/12/08

#### Description

Design and build a new landing page to launch the Node Referral Program, covering program details, how to join, and the resources participants need.
This is a large page, so kick off requirements, copy, and design with the Comms team at the start of October.

#### Deliverables

- Approved page structure, copy, and design for the Node Referral Program.
- A responsive landing page on `logos.co` with join flow links and participant resources.
- Desktop and mobile QA, plus Umami tracking on key calls to action.
- [feat(web): add standalone Logos Node Referral Programme page](https://github.com/logos-co/logos-web/pull/360)
- [fix(web): replace the node programme landing page](https://github.com/logos-co/logos-web/pull/401)

### Basecamp landing page revamp

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:basecamp-lp`
- owner: Jinho
- status: done
- start-date: 2026/10/01
- end-date: 2026/12/15

#### Description

Fully redesign the Basecamp landing page based on feedback about the current version.
Make the page more explanatory, expand its content, and focus it on conversion.

#### Deliverables

- A summary of the collected feedback and the redesign goals agreed with Comms.
- Approved redesign and copy.
- A rebuilt, responsive Basecamp page with conversion events tracked in Umami.
- [logos-co/logos-web#112](https://github.com/logos-co/logos-web/issues/112) Install Basecamp is throught web wrongly implemented
- [logos-co/logos-web#238](https://github.com/logos-co/logos-web/pull/238) feat(web): renew Basecamp landing page
- [logos-co/logos-web#253](https://github.com/logos-co/logos-web/pull/253) fix(web): use full-resolution Basecamp build screenshot
- [logos-co/logos-web#259](https://github.com/logos-co/logos-web/pull/259) fix(web): clarify Basecamp participation copy
- [logos-co/logos-web#347](https://github.com/logos-co/logos-web/pull/347) fix: update Basecamp node guide version label
- [fix(web): add pre-launch dialog for Basecamp app cards](https://github.com/logos-co/logos-web/pull/422)
- [Basecamp page: "Load app →" does nothing when Basecamp isn't installed](https://github.com/logos-co/logos-web/issues/421)
- [fix(content): match the Basecamp wallet privacy copy to what the apps do](https://github.com/logos-co/logos-web/pull/482)
- [fix(content): small accuracy fixes on the Basecamp and stack pages](https://github.com/logos-co/logos-web/pull/485)
- [fix(content): say the Basecamp node runs on macOS and Linux](https://github.com/logos-co/logos-web/pull/481)
- [content(basecamp): remove the Swap ETH and LEZ tokens guide link](https://github.com/logos-co/logos-web/pull/464)
- [Basecamp download: after the file arrives, show the next steps for the person's system](https://github.com/logos-co/logos-web/issues/520)

### RFP and Lambda Prize landing page updates

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:rfp-lambda-prize-lp`
- owner: Jinho
- status: done
- start-date: 2026/11/01
- end-date: 2026/11/10

#### Description

Revisit the RFP and Lambda Prize pages to support the new focus on developer programs, making them more informative and conversion driven.
Audit the current pages and agree a design strategy with Comms before starting the redesign.

#### Deliverables

- An audit of the current RFP and Lambda Prize pages and an agreed design strategy.
- Updated, responsive RFP and Lambda Prize pages based on that strategy.
- QA and Umami tracking on the developer program calls to action.
- [logos-co/logos-web#255](https://github.com/logos-co/logos-web/pull/255) feat(web): add developer programmes and Lambda Prize v3 pages
- [logos-co/logos-web#279](https://github.com/logos-co/logos-web/pull/279) feat(web): refresh RFP programme page
- [Use GitHub data across programme pages](https://github.com/logos-co/logos-web/pull/315)
- [logos-co/logos-web#365](https://github.com/logos-co/logos-web/pull/365) fix(web): update Railgun developer programmes copy

### Parallel Societies campaign landing page

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:parallel-societies-lp`
- owner: Jinho
- status: done
- start-date: 2026/11/01
- end-date: 2026/12/15

#### Description

Build an informational campaign page that showcases events and live operations across the ecosystem and explains the "Parallel Societies" idea through a recap of past events.
The page links out to other properties, such as Luma, for details. It is not meant to drive registrations.

#### Deliverables

- Approved copy, event list, and media for past Parallel Societies events.
- A responsive campaign page with outbound links to event properties.
- Desktop and mobile QA.
- [Restore the Parallel Society static homepage and policy pages](https://github.com/acid-info/parallel-society/pull/4)
- Restored the [Parallel Society homepage](https://ps.logos.co/) as a static site without Sanity, using archived speaker profiles, schedules and the coalition directory.
- Restored the [Parallel Society policy pages](https://github.com/acid-info/parallel-society/commit/edcc5043ca7955f05b21d5fc2fead4e03f1d0163).

### Thesis Phase 3 deployment

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:thesis-phase-3`
- owner: Jinho
- status: not started
- start-date: 2026/11/01
- end-date: 2026/11/30

#### Description

Deploy the new web experience for the final stage of the Thesis campaign. The Hype agency is building and testing it.
Hype also owns the content updates to Past Present Future (see the Past Present Future task). This task covers receiving the packaged code, deploying it, and verifying it in production.
Agree on the handover format, hosting and routes, analytics requirements, and the launch date with Hype and Comms before November.

#### Deliverables

- An agreed handover checklist covering package format, routes, environment, and analytics.
- The Phase 3 experience deployed to production on its agreed route or domain.
- Post-deploy checks on desktop and mobile, routing, and tracking.

### End of Year Recap campaign

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:eoy-recap`
- owner: Jinho/JulesFiliot
- status: not started
- start-date: 2026/11/01
- end-date: 2026/12/31

#### Description

Deliver an interactive web experience that walks through the full Logos thesis to close out the year.
Design and production ownership (in-house or agency) is still to be decided. Confirm scope, ownership, and timeline with Comms in early November.

#### Deliverables

- An agreed scope, production approach, and timeline.
- An approved design and narrative structure.
- The interactive recap experience, launched and QA'd on desktop and mobile.

### Ad hoc features

- fully qualified name: `ift-ts:web:logos:2026q4-logos-website:ad-hoc-features`
- owner: Jinho/JulesFiliot
- status: done
- start-date: 2026/10/01
- end-date: 2026/12/15

#### Description

Implement prioritized new Logos website features requested during Q4, including new pages, campaign experiences, forms, or integrations as requirements become clear.
Capture requests, agree scope and acceptance criteria with stakeholders, and schedule delivery according to priority and capacity.
Create dedicated roadmap tasks when a request grows into a substantial project.

#### Deliverables

- Scoped feature issues with acceptance criteria and stakeholder requirements.
- PRs and released features with validation or stakeholder review results.
- [logos-co/logos-web#232](https://github.com/logos-co/logos-web/issues/232) Improve blog article templates with a standard Basecamp CTA and bespoke content blocks
- [logos-co/logos-web#220](https://github.com/logos-co/logos-web/issues/220) Local events Newsletter
- [logos-co/logos-web#224](https://github.com/logos-co/logos-web/pull/224) feat(web): local events newsletter signup rules
- [logos-co/logos-web#248](https://github.com/logos-co/logos-web/pull/248) fix(web): load calendar events dynamically
- [logos-co/logos-web#241](https://github.com/logos-co/logos-web/pull/241) feat: city autocomplete in the footer and funnel forms
- [logos-co/logos-web#261](https://github.com/logos-co/logos-web/issues/261) Migrate Waku blog posts to Logos Articles
- [logos-co/logos-web#262](https://github.com/logos-co/logos-web/pull/262) feat(web): migrate Waku articles for staging review
- [logos-co/logos-web#265](https://github.com/logos-co/logos-web/pull/265) fix(web): correct Waku article duplication and MDX rendering
- [logos-co/logos-web#266](https://github.com/logos-co/logos-web/pull/266) feat(web): publish approved Waku articles on Logos Media
- [logos-co/logos-web#250](https://github.com/logos-co/logos-web/pull/250) feat(web): add museum exhibit submission modal
- [logos-co/logos-web#264](https://github.com/logos-co/logos-web/issues/264) Build a Logos community forum with modern tech stacks
- [logos-co/logos-web#256](https://github.com/logos-co/logos-web/issues/256) feat(web): derive the country from the picked city in newsletter forms
- [logos-co/logos-web#268](https://github.com/logos-co/logos-web/pull/268) feat(web): derive the country from the picked city
- [logos-co/logos-web#296](https://github.com/logos-co/logos-web/pull/296) feat(web): add the Muster case study
- [logos-co/logos-web#305](https://github.com/logos-co/logos-web/pull/305) fix(web): crop the Muster social card to 1200x630
- [logos-co/logos-web#306](https://github.com/logos-co/logos-web/pull/306) fix(web): apply Jamie's confirmed Muster copy edits
- [feat(web): add the RAILGUN case study](https://github.com/logos-co/logos-web/pull/280)
- [fix(web): remove Railgun image quote](https://github.com/logos-co/logos-web/pull/330)
- [feat(web): add Railgun broadcaster message statistic](https://github.com/logos-co/logos-web/pull/334)
- [fix(web): correct Railgun website link](https://github.com/logos-co/logos-web/pull/335)
- [Fix the mobile RAILGUN diagram width](https://github.com/logos-co/logos-web/pull/339)
- [fix(web): align the Muster hero logos](https://github.com/logos-co/logos-web/pull/311)
- [fix(web): refine the Muster cover logo alignment](https://github.com/logos-co/logos-web/pull/313)
- [logos-co/logos-web#349](https://github.com/logos-co/logos-web/pull/349) feat(web): add Field Station case study
- [logos-co/logos-web#357](https://github.com/logos-co/logos-web/pull/357) fix(web): restore Field Station button feedback and content motion
- [logos-co/logos-web#359](https://github.com/logos-co/logos-web/pull/359) fix(web): update Field Station OG image to 30 residents
- Published the [Field Station case study](https://logos.co/case-studies/field-station) with a responsive project carousel and Basecamp diagram.
- [feat(web): scaffold the Gateway case study](https://github.com/logos-co/logos-web/pull/405)
- [fix(web): update the Gateway case study social preview image](https://github.com/logos-co/logos-web/pull/459)
- [fix(web): link the Railgun next case study to Gateway](https://github.com/logos-co/logos-web/pull/460)
- [feat(web): add the case studies index and its navigation](https://github.com/logos-co/logos-web/pull/366)
- [fix(web): index the case studies page and Gateway](https://github.com/logos-co/logos-web/pull/461)
- [fix(web): relabel Basecamp checksums link](https://github.com/logos-co/logos-web/pull/424)
- Published the [Gateway case study](https://logos.co/case-studies/gateway) with responsive layouts, an atomic-swap diagram and reviewed text.
- Published the [Case Studies index](https://logos.co/case-studies), added it to Explore and verified the index and Gateway in the production sitemap.
