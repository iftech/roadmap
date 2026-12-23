---
title: Anoncomms Evaluation
tags:
  - "2027q1"
  - "dst"
  - "logos"
draft: false
description: "Maintain service discovery experiments and measure the impact of Mix on Storage and Delivery."
---

`ift-ts:dst:logos:2027q1-anoncomms-evaluation`

## Description

We will keep the service discovery experiments up to date and rerun them as the protocol evolves.
As compatible builds become available, we will compare Storage and Delivery workloads with and without Mix.

## Task List

### Service discovery maintenance and ongoing experiments (recurring)

* fully qualified name: `ift-ts:dst:logos:2027q1-anoncomms-evaluation:service-discovery`
* owner: Alberto
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Maintain the network-wide and targeted peer discovery scenarios, their metrics and their plots.
Rerun affected scenarios after changes, when the team reports unexpected results or when a fix needs verification.
Compare discovery times and success rates with previous runs under the same conditions.

#### Deliverables
- Code:
- Report:


### Mix with Storage

* fully qualified name: `ift-ts:dst:logos:2027q1-anoncomms-evaluation:mix-with-storage`
* owner: Alberto
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Extend the [Storage experiment](https://github.com/iftech/10ksim/pull/454) to upload and retrieve the same files directly and through Mix.
Vary file size and concurrent client count, verify downloaded contents and record timeouts separately from integrity failures.

#### Deliverables
- Code:
- Report:


### Mix with Delivery

* fully qualified name: `ift-ts:dst:logos:2027q1-anoncomms-evaluation:mix-with-delivery`
* owner: TBD
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Run the same Logos Delivery workload with Mix enabled and disabled.
Keep the topology, message sizes and publish rate fixed to isolate the effect of routing messages through Mix.

#### Deliverables
- Code:
- Report:

