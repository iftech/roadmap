---
title: Logos Media Migration
tags:
  - "2027q1"
  - "web"
  - "logos"
draft: false
description: Finish moving Logos articles and podcasts from Strapi to the Logos CMS, then retire Strapi and the old blog.
---

`ift-ts:web:logos:2027q1-logos-media-migration`

## Description

Finish the work started in [[web/logos/2026q4-logos-media-migration|2026q4-logos-media-migration]]. Articles and podcasts are already published on [logos.co/media](https://logos.co/media), and `blog.logos.co` redirects there. The content is still written in Strapi, so Q1 switches writing and publishing to the Logos CMS and retires the old services.

## Task List

### Move Logos media from Strapi to the Logos CMS

- fully qualified name: `ift-ts:web:logos:2027q1-logos-media-migration:strapi-to-logos-cms`
- owner: JulesFiliot
- status: in progress (90%)
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

The CMS features and the content import are ready. What remains is to have the content team test the new workflow, fix the problems they find, switch `/media` to the Logos CMS, and retire Strapi. The full plan is in [logos-co/logos-web#375](https://github.com/logos-co/logos-web/issues/375).

#### Deliverables

- The content team writes, previews, publishes, and retracts an article through the Logos CMS on staging, with the problems they report fixed.
- `/media` on logos.co reading from the Logos CMS instead of Strapi, after a final content import: [logos-co/logos-web#445](https://github.com/logos-co/logos-web/pull/445).
- The Strapi importer removed: [logos-co/logos-web#446](https://github.com/logos-co/logos-web/pull/446).
- Strapi and the old blog shut down by Infra, with the remaining feed and policy page redirects in place and a database backup kept.

### Legacy code cleanup

- fully qualified name: `ift-ts:web:logos:2027q1-logos-media-migration:legacy-cleanup`
- owner: Jinho
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Remove the code that only exists because of the old Waku blog and Strapi, so the CMS can be maintained without knowing the migration history. This starts once the Strapi importer is removed.

#### Deliverables

- PRs for [logos-co/logos-web#529](https://github.com/logos-co/logos-web/issues/529), with existing articles, podcasts, and feeds unchanged for readers.
- CMS documentation that describes the current system.
