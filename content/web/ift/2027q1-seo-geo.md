---
title: SEO & GEO
tags:
  - "2027q1"
  - "web"
  - "ift"
draft: false
description: Audit SEO and GEO across IFT's main websites, track results in Search Console, and fix the highest-priority issues.
---

`ift-ts:web:ift:2027q1-seo-geo`

## Description

Check how easily people can find IFT's main websites through search engines and AI assistants, fix the most important problems, and track the results. SEO covers search engines such as Google. GEO (generative engine optimization) covers answers from AI tools such as ChatGPT, Claude, Gemini, and Perplexity.

status.app had a technical SEO audit in [[web/status/2026q3-status-website|Q3 2026]], and logos.co had fixes based on Search Console findings in the same quarter ([logos-co/logos-web#153](https://github.com/logos-co/logos-web/pull/153)). This work applies the same checks to the main websites together and compares their results in one place.

**Scope**

- logos.co, status.app, and free.technology are the core websites.
- Other websites, such as docs.logos.co, nimbus.team, and keycard.tech, are added once their owners agree.
- New pages and marketing copy stay in each website's own roadmap.

## Task List

### Site audit

- fully qualified name: `ift-ts:web:ift:2027q1-seo-geo:site-audit`
- owner: Jinho
- status: not started
- start-date: 2027/01/01
- end-date: 2027/01/29

#### Description

Run the same technical SEO check on each website: indexing, sitemap, robots.txt, canonical URLs, redirects, broken links, page titles and descriptions, structured data, and mobile Core Web Vitals. For status.app, start by checking whether the Q3 2026 fixes held up.

#### Deliverables

- Final list of websites in scope, with an owner for each.
- Audit results for each website, using one shared checklist.
- Issues opened in each website's repository, ordered by expected impact.

### Search Console tracking

- fully qualified name: `ift-ts:web:ift:2027q1-seo-geo:search-console-tracking`
- owner: Jinho
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Make sure the Web team can access Search Console for every website in scope, then review the results every month. Track clicks, impressions, click-through rate, average position, and indexed pages, and look into any sudden drop.

#### Deliverables

- Search Console access confirmed or set up for each website, with its sitemap submitted.
- January baseline for each website, including its top pages and search queries.
- Monthly summary of changes, likely causes, and next actions.
- Q1 closing report comparing March with the January baseline.

### SEO fixes

- fully qualified name: `ift-ts:web:ift:2027q1-seo-geo:seo-fixes`
- owner: Jinho
- status: not started
- start-date: 2027/02/01
- end-date: 2027/03/31

#### Description

Fix the highest-priority issues from the audit, starting with pages that cannot be indexed and pages with the most search traffic. Check logos.co again after the [[web/logos/2027q1-logos-website-comms|website refresh]] and the [[web/ift/2027q1-infra|media migration]], since both change existing pages or image URLs.

#### Deliverables

- Merged fixes for the agreed high-priority issues on each website.
- Search Console or crawl results confirming that the fixes work.
- Remaining issues listed with a priority for Q2.

### GEO check and improvements

- fully qualified name: `ift-ts:web:ift:2027q1-seo-geo:geo-check`
- owner: Jinho
- status: not started
- start-date: 2027/02/01
- end-date: 2027/03/31

#### Description

Ask the main AI tools a fixed set of questions about Logos, Status, and IFT, and record whether the answers are correct and whether they link to our websites. Check that robots.txt and firewall rules allow the AI crawlers we want. status.app and docs.logos.co already have an `llms.txt` file, while logos.co and free.technology do not, so decide whether adding one is worthwhile.

#### Deliverables

- Question list for each website, with answers and cited sources recorded in February and again in March.
- Agreed list of AI crawlers to allow or block, applied to each website.
- Content or structured data fixes for wrong or missing answers.
- Decision on `llms.txt` for logos.co and free.technology, with the reasons.
