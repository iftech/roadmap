---
title: Libp2p Evaluation
tags:
  - "2026q4"
  - "dst"
  - "ift"
draft: false
description: "Test libp2p on each new version or feature
and look for regressions,
learn scaling properties and run scaling studies."
---

`ift-ts:dst:ift:2026q4-libp2p-evaluation`


## Description

Test libp2p on each new version or requested feature
and look for regressions,
learn scaling properties and run scaling studies,
understand the limits of Waku and its behaviour.
Deliver reports and actionable insights.
Do this monthly, reliably, with documentation of findings.

The scope of this commitment depends on the P2P team
work and improvements, and it is subjected to change.

## Task list

### Regression testing (recurring)

* fully qualified name: `ift-ts:dst:ift:2026q4-libp2p-evaluation:regression-testing`
* owner: Alan
* status: in progress (50%)
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
Run different scenarios
and collect evidence and data
of libp2p's behaviour.

Test for known regressions
that have occurred in the past
and ensure they don't happen again.

#### Deliverables

- Code:
    - [iftech/10ksim#418](https://github.com/iftech/10ksim/pull/418) Connection cap and bootstrap image options for the nim-libp2p nodes
    - [iftech/10ksim#419](https://github.com/iftech/10ksim/pull/419) Partition analysis: phases from each message's publish record
    - [iftech/10ksim#420](https://github.com/iftech/10ksim/pull/420) Partition cut scenario: cut a formed network in two and heal it
- Reports:
    - Tested Kademlia liveness-loop and bucket-rotation changes and updated the [nim-libp2p v2.4.0 regression report](https://app.notion.com/p/3dd8f96fb65c81c194b8ce51ea753a52).
    - [nim-libp2p v2.5.0 regression report](https://github.com/iftech/dst-reports/blob/main/nim-libp2p-regression/v2.5.0/v2.5.0.md)
    - [nim-libp2p v2.5.2 regression report](https://github.com/iftech/dst-reports/blob/main/nim-libp2p-regression/v2.5.2/v2.5.2.md)
- Other:
    - Ran nim-libp2p v2.5.0 regression tests at 1,000 nodes on Kubernetes and Shadow, including degraded, churn and partition scenarios.
    - Ran the cluster matrix at cap 1,100 to compare with v2.4.0.
    - Found increased yamux memory per node in builds using Chronos 4.2.2, also confirmed with Chronos 4.4.1.
    - Confirmed with a controlled rerun that the lower publish rate explains the v2.3.0 bandwidth gap; ran four v2.4.0 repeats to measure variation.
    - Ran the nim-libp2p v2.5.2 regression campaign on the cluster and in Shadow.
    - Found publishers delaying QUIC 50 KB message sends by up to 630 ms on nodes 3, 4 and 5, where CPU frequency was lower than on nodes 1 and 2.

### Interop at scale

* fully qualified name: `ift-ts:dst:ift:2026q4-libp2p-evaluation:interop-at-scale`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
Run different scenarios
and collect evidence and data
of libp2p's behaviour using 
different implementations.


#### Deliverables
- Code:
- Reports:


### Automatic reporting

* fully qualified name: `ift-ts:dst:ift:2026q4-libp2p-evaluation:automatic-reporting`
* owner: Alan
* status: done
* start-date: 2026/10/01
* end-date: 2026/11/03

#### Description
Make use of the main tools available in the main repository to perform automatic analysis and reporting for
libp2p team, either by commit, each X amount of time or triggered manually.


#### Deliverables
- Code:
    - [iftech/10ksim#443](https://github.com/iftech/10ksim/pull/443) Run nodes from any image, triggered manually from GitHub
    - [iftech/10ksim#445](https://github.com/iftech/10ksim/pull/445) run-nodes: self-terminating groups, node failures as results
    - [iftech/10ksim#446](https://github.com/iftech/10ksim/pull/446) run-nodes: allow count 0 to skip a group
    - [iftech/10ksim#447](https://github.com/iftech/10ksim/pull/447) run-nodes: name log files after nodes and reword the summary
    - [iftech/10ksim#448](https://github.com/iftech/10ksim/pull/448) run-nodes: optional tag that replaces every group's image tag
    - [iftech/10ksim#456](https://github.com/iftech/10ksim/pull/456) Run nodes: attach every node's logs to every run
- Reports:
