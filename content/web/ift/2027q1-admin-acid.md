---
title: Admin Acid
tags:
  - "2027q1"
  - "web"
  - "ift"
draft: false
description: Maintain the Logos admin backend and handle requests for its emails, Notion automations, newsletters, and events.
---

`ift-ts:web:ift:2027q1-admin-acid`

## Description

[admin-acid.logos.co](https://admin-acid.logos.co/) ([acid-info/admin-acid.logos.co](https://github.com/acid-info/admin-acid.logos.co)) is the internal dashboard and backend behind the Movement team's funnel emails, the form auto-replies, the newsletters, the local events emails, and the events calendar.

The Notion and emailing work planned in [[web/ift/2026q4-admin-acid|2026q4-admin-acid]] is complete. In Q1, one maintenance task keeps the backend running, and changes to emails or Notion automations are handled as ad hoc requests, most of which come from the Movement team.

The logos.co forms that feed the funnel are part of the website and are tracked under [[web/logos/2027q1-logos-website-movement|Logos Website Movement]].

## Task List

### Maintenance

- fully qualified name: `ift-ts:web:ift:2027q1-admin-acid:maintenance`
- owner: Jinho/JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Keep the backend and its connections to Notion, Ghost, Luma, and the email service working as they change. This covers dependency and security updates, the nightly checks, the email template backups, and production failures.

#### Deliverables

- PRs in `acid-info/admin-acid.logos.co` for upkeep, dependency and security updates, and production fixes.
- Nightly test and security checks passing, with each failure fixed or tracked in an issue.
- Documentation kept up to date, including the Notion properties that the emails depend on.

### Ad hoc requests

- fully qualified name: `ift-ts:web:ift:2027q1-admin-acid:ad-hoc-requests`
- owner: Jinho/JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Handle requests from the teams that use the backend, by priority and capacity. Most are expected from the Movement team: new or updated email templates, changes to when emails are sent, and Notion database or automation changes. Newsletter, local events, and calendar requests from other teams are also covered. A request that grows into a larger project gets its own roadmap task.

#### Deliverables

- An issue for each larger request, with the scope agreed with the requester.
- PRs, email templates, and Notion changes delivered and checked by the requester.
