---
title: nim-libp2p Evaluation
tags:
  - "2027q1"
  - "dst"
  - "ift"
draft: false
description: "Test libp2p on each new version or feature
and look for regressions,
learn scaling properties and run scaling studies."
---

`ift-ts:dst:ift:2027q1-libp2p-evaluation`

## Description

Test libp2p on each new version or requested feature
and look for regressions,
learn scaling properties and run scaling studies,
understand the limits of Waku and its behaviour.
Deliver reports and actionable insights.
Do this monthly, reliably, with documentation of findings.

The scope of this commitment depends on the P2P team
work and improvements, and it is subjected to change.

## Task List

### Regression testing (recurring)

* fully qualified name: `ift-ts:dst:ift:2027q1-libp2p-evaluation:regression-testing`
* owner: Alan
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Run the candidate and the previous release with the same workload on 1,000 nodes.
Measure delivery, latency, memory and bandwidth before, during and after a disruption.
Repeat unexpected results and use Shadow to check whether they also occur in simulation.

#### Deliverables
- Code:
- Report:


### Interoperability at scale

* fully qualified name: `ift-ts:dst:ift:2027q1-libp2p-evaluation:interop-at-scale`
* owner: TBD
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Agree on a second implementation and supported transports with the P2P team.
Compare peer connectivity and message delivery in a mixed network against a nim-libp2p-only run of the same size.

#### Deliverables
- Code:
- Report:
