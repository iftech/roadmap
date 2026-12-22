---
title: Messaging Evaluation
tags:
  - "2026q4"
  - "dst"
  - "logos"
draft: false
description: "Test Messaging on each new version or requested feature
and look for regressions,
learn scaling properties and run scaling studies."
---

`ift-ts:dst:logos:2026q4-messaging-evaluation`

## Description
Test Messaging on each new version or requested feature
and look for regressions,
learn scaling properties and run scaling studies,
understand the limits of Messaging and its behaviour.
Deliver reports and actionable insights.
Do this monthly, reliably, with documentation of findings.

## Task list

### Regression testing (recurring)

* fully qualified name: `ift-ts:dst:logos:2026q4-messaging-evaluation:regression-testing`
* owner: Alan
* status: in progress (50%)
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
Run different scenarios
and collect evidence and data
of Messaging's behaviour.

Test for known regressions
that have occurred in the past
and ensure they don't happen again.

#### Deliverables
- Code:
    - [iftech/10ksim#415](https://github.com/iftech/10ksim/pull/415) Full logos delivery experiment
    - [iftech/10ksim#416](https://github.com/iftech/10ksim/pull/416) Subscribe the filter clients in full logos delivery and keep them subscribed
    - [iftech/10ksim#417](https://github.com/iftech/10ksim/pull/417) Check each store node's archive in full logos delivery
    - [iftech/10ksim#411](https://github.com/iftech/10ksim/pull/411) Delivery latency per path and resources per node type for logos delivery runs
    - [logos-messaging: optional Store and Edge nodes](https://github.com/iftech/10ksim/pull/463)
- Reports:
    - Completed a full relay, lightpush, filter, and store run for [Logos Messaging PR 4347](https://app.notion.com/p/3ea8f96fb65c812a9ae2dc71ef28860e).
    - Repeated the PR 4347 full delivery test three times at the configured publish rate to validate the [full delivery report](https://app.notion.com/p/3ea8f96fb65c812a9ae2dc71ef28860e).
    - Completed the [Logos Delivery v0.40.0-rc.1 Store and Edge regression report](https://app.notion.com/p/40e8f96fb65c819aa6ddd04a3a8c106a)
    - Confirmed in two follow-up runs that Store backfill exhausts node connections and causes send-confirmation timeouts.
    - Updated the [Logos Delivery v0.40.0-rc.1 regression report](https://app.notion.com/p/40e8f96fb65c819aa6ddd04a3a8c106a) with rc.2 and rc.3 results from 1,000-node runs.
    - Confirmed the Store connection fix in v0.40.0-rc.2 and the Edge-to-Core lightpush delivery fix in rc.3 at 1,000 nodes.
    - Ran v0.40.0-rc.2 with 60 minutes of message sending to examine where relay connection counts level off.
    - Ran logos-delivery v0.41.0-rc.0 regression tests at 1,000 nodes and found Edge nodes stopped receiving filter-server messages after about a minute.
    - [logos-messaging/logos-delivery#4842](https://github.com/logos-messaging/logos-delivery/issues/4842) Filter push streams leak over QUIC with nim-libp2p 2.5, Edge nodes stop receiving
    - Confirmed the filter-stream fix in logos-delivery v0.41.0-rc.2 against v0.40.0 using 1 KB and 50 KB messages.
    - [Logos Delivery v0.41.0-rc.0 regression report](https://github.com/iftech/dst-reports/blob/main/logos-delivery-regression/v0.41.0/v0.41.0-rc.0.md)
    - [Logos Delivery v0.41.0-rc.2 regression report](https://github.com/iftech/dst-reports/blob/main/logos-delivery-regression/v0.41.0/v0.41.0-rc.2.md)
    - [Logos Delivery v0.42.0-rc.0 regression report against v0.41.1](https://github.com/iftech/dst-reports/blob/main/logos-delivery-regression/v0.42.0/v0.42.0-rc.0.md)
    - Completed follow-up Store message-copy runs and updated the regression report: the observed difference was run-to-run variation.

### Messaging API — General Availability
* fully qualified name: `ift-ts:dst:logos:2026q4-messaging-evaluation:messaging-api`
* owner: Alan
* status: done
* start-date: 2026/10/19
* end-date: 2026/11/10

#### Description

Prepare and launch normal regression experiments using the new messaging API and raise concerns
or changes needed if it is necessary to facilitate the analysis. Report similar results to standard
regression reports.

#### Deliverables
- Code:
    - [iftech/10ksim#449](https://github.com/iftech/10ksim/pull/449) logos-messaging: experiment for the logos delivery Messaging API
    - [iftech/10ksim#450](https://github.com/iftech/10ksim/pull/450) logos-messaging: post-run analysis
    - [iftech/pod-api-requester#12](https://github.com/iftech/pod-api-requester/pull/12) Messaging send route for the logos delivery Messaging API
    - [iftech/pod-api-requester#11](https://github.com/iftech/pod-api-requester/pull/11) Send no body on GET when params are empty
    - [iftech/10ksim#455](https://github.com/iftech/10ksim/pull/455) logos-messaging: standard mesh size readiness probe after a one-time subscription check
    - [iftech/10ksim#452](https://github.com/iftech/10ksim/pull/452) logos-messaging: scrape metrics and draw the standard plots over the sending window
    - [logos-messaging/logos-delivery#4651](https://github.com/logos-messaging/logos-delivery/issues/4651) Increase in CPU usage
    - [logos-messaging/logos-delivery#4652](https://github.com/logos-messaging/logos-delivery/issues/4652) Fix incorrect health report for relay or core mode
    - Extended the Messaging API experiment to Store and Edge nodes and completed an initial small run.
- Reports:
    - Added 1,000-node runs varying settling time, full-mesh readiness, and CPU limits to the [Messaging API baseline report](https://app.notion.com/p/4008f96fb65c81f9a5edd2818ffb766b).
- Other:
    - Ran Messaging API baseline experiments with 100 and 1,000 nodes.
    - Confirmed the Messaging API CPU-usage and Edge health-check fixes.
    - Ran the Store and Edge Messaging API experiment with 1,000 nodes.



### load metric

* fully qualified name: `ift-ts:dst:logos:2026q4-messaging-evaluation:load-metric`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
Include new metric (`event_loop_accumulated_lag_secs`) for load in logos-delivery experiments introduced in https://github.com/logos-messaging/logos-delivery/pull/3833

#### Deliverables
- Code:
- Reports:


### Scalable Data Sync
> *Note*: This needs more input from project
* fully qualified name: `ift-ts:dst:logos:2026q4-messaging-evaluation:scalable-data-sync`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

TBD

#### Deliverables
- Code:
- Reports:


### Reliable Channel API — General Availability
> *Note*: This needs more input from project
* fully qualified name: `ift-ts:dst:logos:2026q4-messaging-evaluation:reliable-channel-api`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

TBD

#### Deliverables
- Code:
- Reports:


### RLN on Logos Blockchain
> *Note*: This needs more input from project
* fully qualified name: `ift-ts:dst:logos:2026q4-messaging-evaluation:rln-logos-blockchain`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

TBD

#### Deliverables
- Code:
- Reports:
