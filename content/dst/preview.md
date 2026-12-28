---
title: DST Roadmap Preview
tags:
- dst
- vac
---

## Roadmap Preview

### 2027Q1

This quarter, DST will focus on repeatable release comparisons and on how Logos components perform together under load.

- Check that [[dst/ift/2027q1-dst-lab|lab reservations]] protect long experiments from scheduled jobs.
  Verify that the [[dst/ift/2027q1-dst-tooling|dashboard]] reproduces the figures in regression reports.
- Compare [[dst/ift/2027q1-libp2p-evaluation|nim-libp2p]] and [[dst/logos/2027q1-messaging-evaluation|Logos Delivery]] candidates with previous releases at 1,000 nodes.
  Check RLN rate limits and obtain sign-off on the [Store Sync report](https://github.com/logos-messaging/pm/issues/509).
- Compare `logos-delivery` and `go-waku` under the same Status workloads to assess whether the next Status release can drop `go-waku`.
- Maintain the [[dst/logos/2027q1-anoncomms-evaluation|AnonComms service discovery experiments]] and rerun them as needed.
  Compare Storage and Delivery workloads with and without Mix as compatible builds become available.
- Run recurring regression tests for [[dst/logos/2027q1-storage-evaluation|Logos Storage file transfers]] and [[dst/status/2027q1-status-evaluation|Status chat and community messages]].
- Measure [[dst/logos/2027q1-blockchain-evaluation|Blockchain testnet resource use]].
- Test Messaging, Storage and Blockchain individually and together in [[dst/logos/2027q1-logos-core-evaluation|Logos Core]].

### Earlier proposals from 2026Q3

- Logos-delivery
  - Keep assisting logos-delivery team with regression analysis on each new version and intermediate candidates
  - Perform theoretical and statistical models
  - Keep analyzing scaling behavior

- Logos-blockchain
  - Keep assisting nomos in regression analysis on each new version
  - Use DST lab to participate in devnets
  - Analyze scaling behavior

- Logos-storage
  - Assist logos-storage with Mix network
 
- Logos-core
  - Discuss how the scenarios can be realized and what specific features are needed.

- nim-libp2p
  - Keep assisting p2p team with regression analysis on each new version
  - Perform theoretical and statistical models
  - Analyze scaling behavior of new functionalities

- IFT-TS
  - Improve lab infrastructure.
  - Introduce live dashboards capable of providing real-time insights into running experiments (e.g., message delivery times, participant node status, etc.)
  - Expand dashboard utilities to interact with real-time experiments.
  - Keep supporting FURPS by doing necessary experiments to projects.
