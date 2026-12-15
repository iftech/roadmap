---

title: Kademlia Provider Storage
tags:
  - "2026q4"
  - "p2p"
  - "ift"
draft: false
description: Allow applications to replace Kademlia record storage

---

`ift-ts:p2p:ift:2026q4-nimlibp2p-kademlia-provider-storage`

## Description

Value records, provider records, and locally provided keys use concrete
in-memory structures. Introduce a replaceable storage interface so downstream
applications can supply their own storage mechanism, including key/value
operations, expiration, and iteration.

## Task List

### Storage Interface

* fully qualified name: `ift-ts:p2p:ift:2026q4-nimlibp2p-kademlia-provider-storage:interface`
* owner: Gabe
* status: in progress (85%)
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Define the operations required by value records, provider records, and locally
provided keys. Specify key/value access, deletion, expiration/TTL, and iteration
semantics, adding other operations only where existing DHT behavior requires them.

#### Deliverables

- Storage interface covering all three record categories
- Documented expiration and iteration semantics
- [iftech/nim-libp2p#3288](https://github.com/iftech/nim-libp2p/pull/3288) refactor(kad): distinct RecordKey type for value records
- [iftech/nim-libp2p#3318](https://github.com/iftech/nim-libp2p/pull/3318) fix(kad): cap provider records per peer
- [iftech/nim-libp2p#3350](https://github.com/iftech/nim-libp2p/pull/3350) feat(kad): define the record store interface
- [feat(kad): store provider records and provided keys in KadStore](https://github.com/iftech/nim-libp2p/pull/3363)
- [feat(kad): public ProvidedKey type for the KadStore provided-key methods](https://github.com/iftech/nim-libp2p/pull/3397)
- [feat(kad): store value records in KadStore](https://github.com/iftech/nim-libp2p/pull/3362)
- [feat(kad): KadStore caps records per peer and evicts at the provided cap](https://github.com/iftech/nim-libp2p/pull/3361)


### Integration And Backend Validation

* fully qualified name: `ift-ts:p2p:ift:2026q4-nimlibp2p-kademlia-provider-storage:integration`
* owner: Gabe
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/15

#### Description

Route Kademlia storage access through the interface and preserve an in-memory
backend. Demonstrate application-supplied storage and verify record lookup,
expiration, and locally provided key iteration across backends.

#### Deliverables

- Replaceable storage integrated into Kademlia
- In-memory backend preserving existing behavior
- Example custom backend and storage contract tests
- [iftech/nim-libp2p#3359](https://github.com/iftech/nim-libp2p/pull/3359) feat(kad): in-memory store for provided keys
- [iftech/nim-libp2p#3356](https://github.com/iftech/nim-libp2p/pull/3356) feat(kad): in-memory store for provider records
- [iftech/nim-libp2p#3532](https://github.com/iftech/nim-libp2p/pull/3532) test(kad): custom store serves every storage call
- [iftech/nim-libp2p#3535](https://github.com/iftech/nim-libp2p/pull/3535) feat(kad): store record gauges and store error counter
- [feat(kad): serve provider addresses only within an address TTL](https://github.com/iftech/nim-libp2p/pull/3534)
- Dropped the example usage from the Kademlia provider-storage work.
