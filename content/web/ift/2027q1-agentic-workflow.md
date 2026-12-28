---
title: Agentic Workflow
tags:
  - "2027q1"
  - "web"
  - "ift"
draft: false
description: Pilot low-cost AI agents that collect requests from GitHub and Discord, fix failed security and dependency checks, and handle docs sync pull requests for the Web team.
---

`ift-ts:web:ift:2027q1-agentic-workflow`

## Description

Run a pilot where AI agents take over recurring work of the Web team, which has two engineers. The agents collect requests so that none is missed, prepare fixes for failed security and dependency checks, and handle the docs pull requests opened by [ai-docs-sync](https://github.com/acid-info/ai-tools/tree/master/tools/ai-docs-sync).

Start small, with free or low-cost models, and measure the result. If the pilot works, more agents can follow.

## Task List

### Web team agent workflow pilot

- fully qualified name: `ift-ts:web:ift:2027q1-agentic-workflow:agent-workflow-pilot`
- owner: Jinho/JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Set up an agent that collects issues, pull requests, and requests from Web-managed GitHub repositories across `logos-co`, `status-im`, and `acid-info` and from agreed Discord channels. It posts them in one channel on the IFT-TS Discord, with a link to the original post and a suggested priority and next step. This matters most for open source contributors, who often do not mention the team on Discord.

The agent also posts a regular summary, reminders for items without a reply, and deadline alerts. The Web team replies, reviews pull requests, and follows up in the original thread.

The model can be changed without changing the workflow. The current proposal is to run the agent for about a week on a free model, [NVIDIA Nemotron](https://openrouter.ai/nvidia/nemotron-3.5-super-vl:free), then about a week on a low-cost model such as [DeepSeek V4.1 Flash](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214), and compare quality and cost.

The use of Nemotron is not decided and is open to discussion, because NVIDIA logs the data its free endpoint receives. If the team uses it, it only gets public data. Otherwise the trial starts with the low-cost model.

#### Deliverables

- Platform chosen for the agents, with the list of GitHub repositories and Discord channels they read.
- Channel on the IFT-TS Discord where the agents post and the team can answer them.
- Requests from GitHub and Discord collected in that channel, checked daily during the trial for missed items and duplicates.
- Summary, reminders for unanswered items, and deadline alerts.
- Decision on whether to use the free NVIDIA model, given its data logging.
- Comparison of the models tried on missed items, wrong suggestions, and cost, with the model chosen.
- Pilot summary covering missed items, time to first reply, cost, and whether to extend the agents.

### Security and dependency fixer

- fully qualified name: `ift-ts:web:ift:2027q1-agentic-workflow:security-dependency-fixer`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Set up an agent that handles failed security and test workflows in the Web repositories. Most of these failures only need a small change, such as a dependency update. The agent reads the failed run, finds the cause, and opens a pull request with the fix. When the fix needs a decision, or has to wait for an upstream release, it explains the cause in the Discord channel instead.

Start with the nightly checks of [admin-acid.logos.co](https://github.com/acid-info/admin-acid.logos.co), which fail often because new advisories and releases appear all the time ([example run](https://github.com/acid-info/admin-acid.logos.co/actions/runs/50954434983)). The repository is private, so this agent uses the low-cost model from the start. Extend it to `logos-web` and `status-web` once its fixes are reliable. The Web team reviews and merges each fix.

#### Deliverables

- List of what the agent may change and what always needs a person, such as security review files and scan settings.
- Agent running on the admin-acid nightly checks, with its pull requests linked here.
- Agent extended to the `logos-web` and `status-web` security and test workflows.
- Results in the pilot summary: failures handled, fixes merged, fixes rejected, and cost.

### Docs sync pull requests

- fully qualified name: `ift-ts:web:ift:2027q1-agentic-workflow:docs-sync-merge`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

ai-docs-sync opens a pull request when the docs of a repository no longer match its code. The Web team merged about 90 of them by hand between late September and late December 2026, and most needed no edits. Let an agent check these pull requests and merge the ones that only change docs and pass the checks. It sends the others to the team in the Discord channel.

#### Deliverables

- Merge rules agreed by the team, including which files a docs pull request may change.
- Agent merging docs pull requests in `logos-web`, `status-web`, `admin-acid.logos.co`, and `ai-tools`.
- Count of pull requests merged by the agent, sent to the team, and corrected after merge.

## Potential follow-up

- Explore using IFT Pulse, GitHub Actions, and Vercel to surface deployment and CMS sync failures with recent changes and relevant logs. Once the checks are reliable, consider retrying a failed staging build once. The Web team handles production deploys, rollbacks, and incident updates.
- Use recurring community questions to identify improvements to docs and web pages.
- Add agents for other recurring work. Evaluate Paperclip if they become hard to manage.
