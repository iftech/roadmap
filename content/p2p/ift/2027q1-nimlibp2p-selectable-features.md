---

title: Selectable nim-libp2p Build Features
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Let downstream applications build nim-libp2p with the protocols and dependencies they use.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-selectable-features`

## Description

Let downstream applications build nim-libp2p with the protocols and dependencies they
use.

## Task List

### Component Selection and Build Validation

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-selectable-features:feature-selection`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Evaluate Nimble feature declarations and conditional compilation with the supported
toolchain. Use them to select individual muxers and make Kademlia, service discovery,
and GossipSub optional. Keep the current default build working and check that disabled
components and their exclusive dependencies are omitted from selective builds.
[Nimble package manager](https://github.com/nim-lang/nimble).

#### Deliverables

- Documented feature selection and dependencies between components.
- Build checks for the existing default, a minimal setup, and representative feature
  combinations.

