---

title: mDNS Peer Discovery
tags:
  - "2026q4"
  - "p2p"
  - "ift"
draft: false
description: Discover local-network libp2p peers through mDNS

---

`ift-ts:p2p:ift:2026q4-nimlibp2p-mdns`

## Description

Implement mDNS discovery so libp2p peers on the same local network can find one
another without manually exchanging addresses or relying on Internet bootstrap
services. Cover discovery lifecycle, interface changes, record and address
handling, expiration, peerstore integration, and application-controlled dialing.

## Task List

### Discovery Lifecycle And Records

* fully qualified name: `ift-ts:p2p:ift:2026q4-nimlibp2p-mdns:discovery`
* owner: Vlado
* status: done
* start-date: 2026/10/01
* end-date: 2026/11/17

#### Description

Implement discovery startup and shutdown, interface handling including network
changes, and record processing. Validate discovered addresses and expire stale
records so discovery follows the current local network.

#### Deliverables

- mDNS discovery with interface-change handling
- Record validation, address processing, and expiration
- Tests for shutdown, network changes, and stale records
- [chore(mdns): add socketoptions](https://github.com/iftech/nim-libp2p/pull/3452)
- [iftech/nim-libp2p#3547](https://github.com/iftech/nim-libp2p/pull/3547) test(mdns): cosmetics
- [iftech/nim-libp2p#3527](https://github.com/iftech/nim-libp2p/pull/3527) fix(mdns): rate limit multicast responses per interface
- [iftech/nim-libp2p#3526](https://github.com/iftech/nim-libp2p/pull/3526) fix(mdns): multicast across interfaces and reply through ingress sockets
- [iftech/nim-libp2p#3525](https://github.com/iftech/nim-libp2p/pull/3525) refactor(mdns): add interface binding primitives and indexed source matching
- [iftech/nim-libp2p#3524](https://github.com/iftech/nim-libp2p/pull/3524) test(mdns): extract shared address fixtures
- [iftech/nim-libp2p#3517](https://github.com/iftech/nim-libp2p/pull/3517) test(mdns): enable multicast tests on macOS


### Peerstore And Connection Policy

* fully qualified name: `ift-ts:p2p:ift:2026q4-nimlibp2p-mdns:peerstore-policy`
* owner: Vlado
* status: done
* start-date: 2026/10/01
* end-date: 2026/11/24

#### Description

Integrate discovered peers and addresses into the peerstore, following the
existing Kademlia integration pattern where applicable. Expose an overridable
connection policy so applications decide whether to dial discovered peers.

#### Deliverables

- Peerstore integration for discovered peers
- Application-controlled dialing policy and usage example
- [feat(mdns): integrate discoveries with the PeerStore](https://github.com/iftech/nim-libp2p/pull/3425)


### Cross-Implementation Interoperability

* fully qualified name: `ift-ts:p2p:ift:2026q4-nimlibp2p-mdns:interop`
* owner: Vlado
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/01

#### Description

Verify local-network discovery and connection establishment with other libp2p
implementations, including address updates and record expiration.

#### Deliverables

- Reproducible cross-implementation mDNS tests
- Interoperability results for discovery, address updates, and expiration
- [iftech/nim-libp2p#3528](https://github.com/iftech/nim-libp2p/pull/3528) test(mdns): interop with rust peer
