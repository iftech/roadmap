---

title: Kademlia Provider Record Withdrawal
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Let applications such as Logos Storage withdraw provider advertisements during graceful shutdown to reduce lookups that return departing peers.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-kademlia-provider-withdrawal`

## Description

Let applications such as Logos Storage withdraw provider advertisements during graceful
shutdown to reduce lookups that return departing peers.

## Task List

### Upstream Specification Proposal

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-kademlia-provider-withdrawal:design`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Use the Logos Storage graceful shutdown case to open a discussion in libp2p/specs
and submit a draft Kad-DHT spec change. Define how peers withdraw only their own
records, how supporting peers handle repeated requests, and how peers without
withdrawal support continue to rely on record expiration. Document expected behavior
when some record holders are unreachable.
[nim-libp2p#3730](https://github.com/iftech/nim-libp2p/issues/3730),
[Storage use case](https://github.com/logos-storage/logos-storage-pm/issues/39),
[Kad-DHT specification](https://github.com/libp2p/specs/blob/master/kad-dht/README.md).

#### Deliverables

- Upstream discussion issue and draft spec PR covering wire semantics, authorization,
  and mixed-version behavior.
- Summary of maintainer feedback and unresolved design questions.

### Opt-in Graceful Withdrawal

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-kademlia-provider-withdrawal:implementation`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Prototype the proposed extension in nim-libp2p and agree with Logos Storage on an
explicit withdrawal API and an opt-in shutdown hook. Define how to find record
holders under churn, stop republication before withdrawal, and bound shutdown time
and concurrency. Document whether to batch requests for nodes advertising many keys.
Keep record expiration as the fallback when withdrawal cannot complete.

#### Deliverables

- Prototype PR with API documentation and an opt-in shutdown example.
- Tests for supported and older peers, ownership, expiration fallback, and shutdown
  while republication is active.
