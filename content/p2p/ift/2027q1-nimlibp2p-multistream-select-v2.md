---

title: Experimental Multistream Select v2
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Prototype the draft multistream-select v2 negotiation protocol and document implementation feedback.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-multistream-select-v2`

## Description

Prototype the draft multistream-select v2 negotiation protocol and document
implementation feedback.

## Task List

### Opt-in Prototype

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-multistream-select-v2:prototype`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Select one connection setup path from the draft for a Q1 prototype. Exercise the
proposed negotiation with a second implementation if available. Record what can be
validated locally and any remaining interoperability gaps.
[libp2p/specs#769](https://github.com/libp2p/specs/pull/769).

#### Deliverables

- Opt-in prototype tied to a specific draft revision.
- Test results for successful negotiation, unsupported protocol selection, and behavior
  with v1 peers where the draft defines coexistence.
- Feedback on ambiguities and prerequisites for broader adoption.
