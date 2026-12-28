---

title: Nimbus, Logos Storage, and Logos Delivery Network Tuning
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Help Nimbus, Logos Storage, and Logos Delivery adopt connection watermarks and GossipSub queue limits, and verify which NAT port mapping backend each uses.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-downstream-network-tuning`

## Description

Help Nimbus, Logos Storage, and Logos Delivery adopt connection watermarks and
GossipSub queue limits, and verify which NAT port mapping backend each uses.

## Task List

### Connection Watermarks

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-downstream-network-tuning:watermarks`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Review each project's peer targets and connection limits. Configure low and high
watermarks where applicable and compare trimming, connection recovery, and protected-
peer behavior under representative connection churn.

#### Deliverables

- Per-project configuration and verification results, with downstream PRs where
  settings need to change.

### GossipSub Queue Byte Limits

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-downstream-network-tuning:byte-queues`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Use the byte-limited GossipSub queues from Q4 where the downstream project uses
GossipSub. Select budgets using observed message sizes and existing priority policies.
Check queue pressure with bursts and slow peers.
[Q4 byte-aware queues](2026q4-nimlibp2p-gossipsub-byte-queues.md).

#### Deliverables

- Per-project byte budgets or applicability findings, with downstream configuration PRs
  and results showing queue limits and delivery behavior under load.

### NAT Port Mapping

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-downstream-network-tuning:nat-port-mapping`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Check whether each project uses nim-libplum through nim-libp2p or directly, or still
depends on a legacy NAT library. Help migrate applicable legacy integrations and verify
port mapping and cleanup.
[Q3 nim-libplum migration](2026q3-nimlibp2p-libplum-nat-traversal.md).

#### Deliverables

- NAT backend inventory for all three projects and migration PRs or tracked blockers
  for integrations still using a legacy backend.
