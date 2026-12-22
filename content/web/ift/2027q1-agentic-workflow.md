---
title: Agentic Workflow
tags:
  - "2027q1"
  - "web"
  - "ift"
draft: false
description: Pilot a shared workflow for triaging community reports and external pull requests.
---

`ift-ts:web:ift:2027q1-agentic-workflow`

## Description

Run a pilot to help the Web team catch community feedback, respond sooner, and give external contributors a clear next step on their reports and pull requests.

## Task List

### Web team agent workflow pilot

- fully qualified name: `ift-ts:web:ift:2027q1-agentic-workflow:agent-workflow-pilot`
- owner: Jinho/Jules
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Schedule the pilot within Q1 once the team confirms the kickoff date. Hermes checks Web-managed GitHub repositories across `logos-co`, `status-im`, and `acid-info` and agreed Discord channels every 30 minutes. It groups related reports in a shared queue, links the original posts, and suggests a priority and next step. Hermes emails the assigned owner when an item needs action. The Web team picks up unassigned items, handles replies and PR reviews, and follows up in the original thread when a fix ships or a PR merges.

#### Deliverables

- **Milestone 1. Set up and check the queue.** Connect the GitHub repositories and Discord channels, set up owner emails, and check the queue daily for missed reports and duplicate alerts.
- **Milestone 2. Use the queue and review the pilot.** Use the queue for daily follow-up and write a pilot summary covering missed items, time to first reply, and how many community reports and external PRs received a clear next step.

## Potential follow-up

- Explore using IFT Pulse, GitHub Actions, and Vercel to surface deployment and CMS sync failures with recent changes and relevant logs. Once the checks are reliable, consider retrying a failed staging build once. The Web team handles production deploys, rollbacks, and incident updates.
- Use recurring community questions to identify improvements to docs and web pages. Evaluate Paperclip if the queue becomes hard to manage.
