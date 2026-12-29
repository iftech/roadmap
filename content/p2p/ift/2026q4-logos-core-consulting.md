---

title: Logos Core Consulting
tags:
  - "2026q4"
  - "p2p"
  - "ift"
draft: false
description: TBD

---

`ift-ts:p2p:ift:2026q4-logos-core-consulting`

## Description

TBD

## Task List

### Consulting

* fully qualified name: `ift-ts:p2p:ift:2026q4-logos-core-consulting:consulting`
* owner: Gabe
* status: in progress (96%)
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Maintain the Logos libp2p module interfaces used by Logos Core. Fix service-discovery advertisement encoding, move event delivery off the Nim event thread, and improve stream-submission error reporting, with changes recorded in module pull requests.

#### Deliverables
- [logos-co/logos-libp2p-module#119](https://github.com/logos-co/logos-libp2p-module/pull/119) chore: pin flake inputs to a commit hashes, update nim-libp2p
- [logos-co/logos-libp2p-module#115](https://github.com/logos-co/logos-libp2p-module/pull/115) feat(kad): add kadWaitBootstrap to wait for the DHT bootstrap after start
- [logos-co/logos-libp2p-module#122](https://github.com/logos-co/logos-libp2p-module/pull/122) fix: newPrivateKey without creating the node
- [logos-co/logos-libp2p-module#123](https://github.com/logos-co/logos-libp2p-module/pull/123) fix: close a dialed stream before releasing it
- [logos-co/logos-libp2p-module#125](https://github.com/logos-co/logos-libp2p-module/pull/125) fix(gossipsub)!: deliver binary payloads as base64
- [logos-co/logos-libp2p-module#124](https://github.com/logos-co/logos-libp2p-module/pull/124) fix(stream): send the read timeout to Nim
- [logos-co/logos-libp2p-module#132](https://github.com/logos-co/logos-libp2p-module/pull/132) fix(service-disco): return encoded advertisements from lookup
- [logos-co/logos-libp2p-module#127](https://github.com/logos-co/logos-libp2p-module/pull/127) fix(events): move event delivery off the Nim event thread
- [logos-co/logos-libp2p-module#128](https://github.com/logos-co/logos-libp2p-module/pull/128) fix(stream): log the submit failure reason in callAsync
- [feat(cbind): separate tcp and quic transport flags](https://github.com/iftech/nim-libp2p/pull/3561)
- [fix(cbind): service_disco_register_interest replies false for a repeated interest](https://github.com/iftech/nim-libp2p/pull/3646)
- [fix(service-disco): return partial lookup results at a deadline](https://github.com/logos-co/logos-libp2p-module/pull/137)
- [fix(cbind): fail service discovery calls after service_disco_stop](https://github.com/iftech/nim-libp2p/pull/3677)
- [chore(cbind): bump nim-ffi past #252 and #263](https://github.com/iftech/nim-libp2p/pull/3734)
