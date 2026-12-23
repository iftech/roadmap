---

title: GossipSub IDONTWANT Handling
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Reduce redundant GossipSub traffic by canceling pending IWANT requests and honoring IDONTWANT for queued messages.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-gossipsub-idontwant`

## Description

Reduce redundant GossipSub traffic by canceling pending IWANT requests and honoring
IDONTWANT for queued messages.

## Task List

### Cancel Pending IWANT

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-gossipsub-idontwant:cancel-iwant`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Track in-flight IWANT requests and send IDONTWANT to eligible peers when the requested
message arrives through another path. Verify that requests for still-missing messages
proceed normally.
[nim-libp2p#1142](https://github.com/iftech/nim-libp2p/issues/1142),
[tracking prerequisite #1136](https://github.com/iftech/nim-libp2p/issues/1136).

#### Deliverables

- PRs covering request tracking and cancellation, with tests for pending requests and
  peers without IDONTWANT support.

### Suppress Queued Messages

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-gossipsub-idontwant:skip-queued-message`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Honor an incoming IDONTWANT for a matching message still in the recipient's non-
priority send queue. Verify that unrelated messages are sent and that discarding a
queued message releases its queue budget.
[nim-libp2p#1137](https://github.com/iftech/nim-libp2p/issues/1137).

#### Deliverables

- Implementation PR and regression tests for IDONTWANT received after the message has
  been queued.
