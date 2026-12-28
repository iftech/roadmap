---
title: Logos Messaging Evaluation
tags:
  - "2027q1"
  - "dst"
  - "logos"
draft: false
description: Run Logos Delivery regressions, test RLN and Store Sync, and evaluate the Status backend switch.
---

`ift-ts:dst:logos:2027q1-messaging-evaluation`

## Description

We will use the [[dst/logos/2026q4-messaging-evaluation|Q4 Messaging API baseline]] to compare each candidate with the previous release.
The tests will cover the Store backfill and Edge subscription failures seen in earlier releases.
We will also test RLN under load, verify Store Sync against agreed expectations and assess whether Status can drop `go-waku` in the next release.

## Task List

### Regression testing (recurring)

* fully qualified name: `ift-ts:dst:logos:2027q1-messaging-evaluation:regression-testing`
* owner: Alan
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Run the 1,000-node scenario with Relay, Core, Edge and Store nodes using 1 KB and 50 KB messages.
Verify that Edge clients keep receiving messages and that Store nodes archive and backfill the expected messages.
Repeat runs when differences could reflect normal variation.

#### Deliverables
- Code:
- Report:


### RLN

* fully qualified name: `ift-ts:dst:logos:2027q1-messaging-evaluation:rln`
* owner: TBD
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Run Logos Delivery with RLN enabled and vary the publish rate around the configured limit.
Check whether messages within the limit reach subscribers and whether nodes reject excess traffic.
Measure delivery latency and resource use as the number of publishers grows.

#### Deliverables
- Code:
- Report:


### Store Sync

* fully qualified name: `ift-ts:dst:logos:2027q1-messaging-evaluation:store-sync`
* owner: TBD
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Agree on the workload and acceptance criteria with the Messaging team for [Store Sync #509](https://github.com/logos-messaging/pm/issues/509).
Start Store nodes with known gaps in their message histories.
Measure how long synchronization takes and verify that each node recovers the expected messages.

#### Deliverables
- Code:
- Report:


### Status logos delivery

* fully qualified name: `ift-ts:dst:logos:2027q1-messaging-evaluation:status-logos-delivery`
* owner: Alberto
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Following encouraging [[dst/status/2026q4-status-evaluation|initial tests]], 
the Status team aims to drop `go-waku` in the next release.
Run the same Status chat and community benchmarks with `logos-delivery` and `go-waku`.
Compare delivery latency, missing messages, duplicates and retransmissions during sustained traffic.

#### Deliverables
- Code:
- Report:
