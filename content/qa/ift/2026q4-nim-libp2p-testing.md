---
title: Nim Libp2p Testing
tags:
  - "2026q4"
  - "qa"
  - "ift"
draft: false
description: Validate new nim-libp2p protocol features, assess Logos module coverage, move reusable interop tests to unified-testing, and maintain test reliability.
---

`ift-ts:qa:ift:2026q4-nim-libp2p-testing`

## Description

Continue nim-libp2p QA with coverage for opt-in dial ranking and backoffs carried over from Q3.
Maintain existing tests as the library evolves and investigate regressions and flaky scenarios.
Cover the protocol features below and move reusable interoperability tests into unified-testing.

## Task List

### Opt-in Dial Ranking and Backoffs Testing

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:opt-in-dial-ranking-and-backoffs`
* owner: radek
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Implement tests for opt-in dial ranking and backoff behavior.
Cover address and transport preference, concurrent dial cancellation, failed-address backoffs, and compatibility when the feature is disabled, in coordination with the P2P team.

#### Deliverables

- PRs adding unit and integration tests for dial ranking and backoffs.
- Tracked defects and coverage gaps found during validation.

### Maintenance

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:maintenance`
* owner: Radek
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/14

#### Description

Provide ongoing QA maintenance for nim-libp2p, including regression fixes, flaky-test investigation, and test updates required by upstream changes.
Handle issue-driven validation that does not require a separate feature-specific task.

#### Deliverables
- [iftech/nim-libp2p#3237](https://github.com/iftech/nim-libp2p/issues/3237) gossipsub: no IHAVE for a subscribed topic once PRUNE empties its mesh
- [iftech/nim-libp2p#3236](https://github.com/iftech/nim-libp2p/issues/3236) gossipsub: a peer that restarts within pruneBackoff is penalised for its GRAFT and kept out of the mesh
- [iftech/nim-libp2p#3238](https://github.com/iftech/nim-libp2p/pull/3238) test: bug reproductions for #3236 and #3237

### GossipSub Topic Streams

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:gossipsub-topic-streams`
* owner: Radek
* status: done
* start-date: 2026/11/03
* end-date: 2026/12/14

#### Description

Test GossipSub topic streams ([stack 3274](https://github.com/iftech/nim-libp2p/stack/3274)).

#### Deliverables

- PRs adding topic-stream tests.
- [iftech/nim-libp2p#3390](https://github.com/iftech/nim-libp2p/issues/3390) gossipsub: a peer that reconnects while still graylisted is disconnected on its first topic stream
- [iftech/nim-libp2p#3391](https://github.com/iftech/nim-libp2p/pull/3391) test(topic-streams):  negotiation and graylisted ControlExtensions repro [1]
- [iftech/nim-libp2p#3398](https://github.com/iftech/nim-libp2p/pull/3398) test(topic-streams): forwarding over topic streams, send budgets and TopicStreamsRecorder [2]
- [iftech/nim-libp2p#3405](https://github.com/iftech/nim-libp2p/pull/3405) test(topic-streams): stream and byte limits, readers side [3]
- [iftech/nim-libp2p#3413](https://github.com/iftech/nim-libp2p/pull/3413) test(topic-streams): message routing, protocol violations and behaviour penalties [4]
- [iftech/nim-libp2p#3419](https://github.com/iftech/nim-libp2p/pull/3419) test(topic-streams): receive side, configuration validation and byte budgets [5]
- [iftech/nim-libp2p#3424](https://github.com/iftech/nim-libp2p/pull/3424) test(topic-streams): stream cleanup, negotiation edges, graylisting and rate limiting [6]
- [iftech/nim-libp2p#3403](https://github.com/iftech/nim-libp2p/issues/3403) gossipsub: a topic stream reader still delivers one frame after a protocol violation
- [iftech/nim-libp2p#3404](https://github.com/iftech/nim-libp2p/issues/3404) gossipsub: a topic handler can still receive a message after GossipSub stops
- [iftech/nim-libp2p#3406](https://github.com/iftech/nim-libp2p/issues/3406) gossipsub: should frames for new topics be dropped silently once incoming and outgoing topic streams reach maxStreams?
- [iftech/nim-libp2p#3411](https://github.com/iftech/nim-libp2p/issues/3411) gossipsub: publish with empty data counts topic stream peers it never sends to
- [iftech/nim-libp2p#3418](https://github.com/iftech/nim-libp2p/issues/3418) gossipsub: topic streams drop messages that the control stream sends when byte budgets are below maxMessageSize
- [test(topic-streams): send side, a peer without a transport and wire format \[7\]](https://github.com/iftech/nim-libp2p/pull/3435)
- [test(topic-streams): split the topic stream test files \[8\]](https://github.com/iftech/nim-libp2p/pull/3438)
- [gossipsub: publish with useCustomStream skips the custom stream for topic stream peers](https://github.com/iftech/nim-libp2p/issues/3432)

### GossipSub Byte Queues

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:gossipsub-byte-queues`
* owner: Radek
* status: done
* start-date: 2026/11/03
* end-date: 2026/12/14

#### Description

Test GossipSub byte queues and queue limits ([PR 3255](https://github.com/iftech/nim-libp2p/pull/3255)).

#### Deliverables

- PRs adding byte-queue tests.
- [test(byte-queues): stall stream tool \[0\]](https://github.com/iftech/nim-libp2p/pull/3454)
- [test(byte-queues): publish, relay and subscribe over a byte budget \[1\]](https://github.com/iftech/nim-libp2p/pull/3445)
- [test(byte-queues): eviction, oversized frames and stream setup \[3\]](https://github.com/iftech/nim-libp2p/pull/3471)
- [test(byte-queues): evictable bytes, sends after disconnect and budget validation \[4\]](https://github.com/iftech/nim-libp2p/pull/3478)
- [gossipsub: maxOutboundQueueBytes is not validated against maxMessageSize](https://github.com/iftech/nim-libp2p/issues/3457)
- [gossipsub: the control stream and topic streams have separate byte limit mechanisms](https://github.com/iftech/nim-libp2p/issues/3459)

### Waggle

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:waggle`
* owner: Radek
* status: done
* start-date: 2026/11/03
* end-date: 2026/12/14

#### Description

Test Waggle protocol behavior and interoperability ([stack 3352](https://github.com/iftech/nim-libp2p/stack/3352)).

#### Deliverables

- PRs adding Waggle tests.
- [iftech/nim-libp2p#3505](https://github.com/iftech/nim-libp2p/pull/3505) test(waggle): switch over QUIC and publishFanout + fix addConnection \[1\]
- [iftech/nim-libp2p#3516](https://github.com/iftech/nim-libp2p/pull/3516) test(waggle): receiving, forwardFanout updates and publishing after received metadata \[2\]
- [iftech/nim-libp2p#3522](https://github.com/iftech/nim-libp2p/pull/3522) test(waggle): topic and stream limits, and restarting Waggle \[3\]
- [iftech/nim-libp2p#3542](https://github.com/iftech/nim-libp2p/pull/3542) test(waggle): received messages and inbound subscription handshakes \[4\]
- [iftech/nim-libp2p#3562](https://github.com/iftech/nim-libp2p/pull/3562) test(waggle): direct streams, queue limits and recursive failure events \[5\]
- [iftech/nim-libp2p#3515](https://github.com/iftech/nim-libp2p/issues/3515) waggle: unsubscribe and removeObject keep the topic state of a topic the node only publishes to, so it still counts toward maxTopics
- [iftech/nim-libp2p#3518](https://github.com/iftech/nim-libp2p/issues/3518) waggle: over QUIC, a node that unsubscribes or restarts Waggle cannot subscribe again
- [iftech/nim-libp2p#3530](https://github.com/iftech/nim-libp2p/issues/3530) waggle: a subscription refused by the node's own stream limit is reported as InvalidData against the subscriber
- [iftech/nim-libp2p#3539](https://github.com/iftech/nim-libp2p/issues/3539) waggle: a subscription stream reset before its handshake is reported as InvalidData
- [iftech/nim-libp2p#3559](https://github.com/iftech/nim-libp2p/issues/3559) waggle: a queued send returns ok(false) when the active write fails, while the peer is subscribed on another connection
- [test(waggle): fanout limits, write and open failures, and pending stream opens \[6\]](https://github.com/iftech/nim-libp2p/pull/3578)
- [test(waggle): connection registration, received metadata and publish refusals \[7\]](https://github.com/iftech/nim-libp2p/pull/3596)

### Early Negotiation and Optimistic Protocol Selection

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:early-negotiation-and-optimistic-selection`
* owner: Radek
* status: not started
* start-date: 2026/11/03
* end-date: 2026/12/31

#### Description

Test early negotiation and optimistic protocol selection ([PR 3216](https://github.com/iftech/nim-libp2p/pull/3216), [PR 3225](https://github.com/iftech/nim-libp2p/pull/3225)).

#### Deliverables

- PRs adding negotiation and protocol-selection tests.

### Logos Libp2p Module Coverage Assessment

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:logos-libp2p-module-coverage`
* owner: Radek
* status: in progress (60%)
* start-date: 2026/11/03
* end-date: 2026/12/31

#### Description

Identify missing test coverage in [logos-libp2p-module](https://github.com/logos-co/logos-libp2p-module).

#### Deliverables

- A coverage-gap report and follow-up issues.
- [test(service-disco): add repro tests for #3653 and #2430](https://github.com/iftech/nim-libp2p/pull/3667)
- [cbind: service_disco_register_interest returns true when the interest is already registered](https://github.com/iftech/nim-libp2p/issues/3644)
- [service-disco: advertiser fills empty registration slots only at the 10-minute maintenance tick](https://github.com/iftech/nim-libp2p/issues/3653)
- [cbind: service discovery durations that the binding accepts overflow and end the process](https://github.com/iftech/nim-libp2p/issues/3656)
- [service-disco: message metrics label the type as ok(register) instead of register](https://github.com/iftech/nim-libp2p/issues/3670)
- [cbind: service_disco_start does not restore adverts, and advertising them again fails](https://github.com/iftech/nim-libp2p/issues/3669)
- [feat: expose service discovery config options](https://github.com/logos-co/logos-libp2p-module/pull/138)
- [test(service disco): calls in the wrong state and advertiser registrations \[1\] + fix `discoRegisterInterest` return value](https://github.com/logos-co/logos-libp2p-module/pull/140)
- [test(service-disco): start and stop, interest, calls after stop and random lookup \[2\]](https://github.com/logos-co/logos-libp2p-module/pull/142)
- [test(service-disco): lookup, registrar waiting times and faster polls \[3\]](https://github.com/logos-co/logos-libp2p-module/pull/143)
- [test(service-disco): ad contents, XPR helpers and node roles \[4\]](https://github.com/logos-co/logos-libp2p-module/pull/144)
- [test(service-disco): improvements \[5\]](https://github.com/logos-co/logos-libp2p-module/pull/146)
- [fix: reject NUL bytes in string arguments instead of cutting them](https://github.com/logos-co/logos-libp2p-module/pull/147)
- [cbind: service_disco calls still run after service_disco_stop](https://github.com/iftech/nim-libp2p/issues/3675)
- [service-disco: a serviceId with a NUL byte is cut short at the NUL](https://github.com/logos-co/logos-libp2p-module/issues/145)
- [test(service-disco): REGISTER task lifetime, Rejected retries and kRegister slots \[1\]](https://github.com/iftech/nim-libp2p/pull/3727)
- [test(service-disco): lookup quota, F_return replies and GET_ADS timeouts \[2\]](https://github.com/iftech/nim-libp2p/pull/3736)

### Unified Testing Migration

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:unified-testing-migration`
* owner: Radek
* status: not started
* start-date: 2026/11/03
* end-date: 2026/12/31

#### Description

Move reusable test code from test-plans into unified-testing.

#### Deliverables

- PRs migrating tests and updating CI references.

### Focused Unit and In-Memory Test Refactoring

* fully qualified name: `ift-ts:qa:ift:2026q4-nim-libp2p-testing:focused-test-refactoring`
* owner: Radek
* status: not started
* start-date: 2026/11/03
* end-date: 2026/12/31

#### Description

Replace unnecessary network setup with unit or in-memory tests ([issue 3326](https://github.com/iftech/nim-libp2p/issues/3326)).

#### Deliverables

- PRs simplifying tests while preserving coverage.
