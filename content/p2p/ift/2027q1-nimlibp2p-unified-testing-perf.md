---

title: Unified Testing Performance Integration
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Add nim-libp2p to libp2p unified-testing so the shared harness can benchmark its throughput and latency.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-unified-testing-perf`

## Description

Add nim-libp2p to libp2p unified-testing so the shared harness can benchmark its
throughput and latency.

## Task List

### Performance Harness Integration

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-unified-testing-perf:benchmark-harness`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Package the dialer and listener for the unified-testing runner and register supported 
configurations, starting with TCP/Noise/Yamux and QUIC v1. 

#### Deliverables

- Upstream PR with a reproducible nim-libp2p benchmark image and matrix entries.
- Recorded upload, download, and latency results for the initial configurations,
  including a run against another implementation.
