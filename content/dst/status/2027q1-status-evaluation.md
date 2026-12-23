---
title: Status Chat Protocol Benchmarks
tags:
  - "2027q1"
  - "dst"
  - "status"
draft: false
description: Check status-go releases for regressions in chat reliability and delivery latency.
---

`ift-ts:dst:status:2027q1-status-evaluation`

## Description

We will reuse the [[dst/status/2026q4-status-evaluation|Q4 chat and community benchmarks]] to check that 
new status-go builds preserve the improvements in message delivery.

## Task List

### Regression testing (recurring)

* fully qualified name: `ift-ts:dst:status:2027q1-status-evaluation:regression-testing`
* owner: Alberto
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Compare each candidate with the previous release using the same backend, community workload and send rate.
Repeat the longer runs when delays or retries increase over time.
Trace delayed messages from arrival through processing and acknowledgement to identify where retries begin.

#### Deliverables
- Code:
- Report:
