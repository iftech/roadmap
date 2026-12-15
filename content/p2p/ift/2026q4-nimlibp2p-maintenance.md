---

title: Nim-libp2p Maintenance
tags:
  - "2026q4"
  - "p2p"
  - "ift"
draft: false
description: Maintain nim-libp2p and evaluate open code review tooling

---

`ift-ts:p2p:ift:2026q4-nimlibp2p-maintenance`

Maintain nim-libp2p through improvements, bug fixes, and user support

## Description

Continue supporting and maintaining the nim-libp2p repository through ongoing improvements, refactoring, and bug fixes.
This includes a range of ad-hoc tasks critical to sustaining code quality, overall stability, correct functionality,
and performance of the project.
Additionally, it provides a platform for addressing small developer requests,
ensuring that nim-libp2p remains functional and usable for its primary users — Nimbus and Waku — helping to meet their evolving needs."


## Task List

### General Maintenance

* fully qualified name: `ift-ts:p2p:ift:2026q4-nimlibp2p-maintenance:maintenance`
* owner: Richard/Vlado/Gabe
* status: in progress (80%)
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Maintain nim-libp2p through ongoing bug fixes, improvements, and user support
as issues arise during the quarter.

#### Deliverables
- [Release v2.3.6](https://github.com/iftech/nim-libp2p/releases/tag/v2.3.6)
- [Release v2.4.0](https://github.com/iftech/nim-libp2p/releases/tag/v2.4.0)
- [logos-messaging/logos-delivery#4376](https://github.com/logos-messaging/logos-delivery/pull/4376) chore: update Python bindings submodule for HTTPS fetches
- [logos-messaging/logos-delivery-python-bindings#10](https://github.com/logos-messaging/logos-delivery-python-bindings/pull/10) fix: fetch Delivery submodule over HTTPS
- [iftech/nim-boringssl#24](https://github.com/iftech/nim-boringssl/pull/24) ci: select GCC 14 before Nim setup
- [status-im/nim-secp256k1#75](https://github.com/status-im/nim-secp256k1/pull/75) Bump version to 0.7.0.8.0 and document version numbering
- [iftech/nim-boringssl#21](https://github.com/iftech/nim-boringssl/pull/21) ci: drop Linux i386 support
- [iftech/nim-libp2p#3173](https://github.com/iftech/nim-libp2p/pull/3173) fix(pubsub): release removed timedcache entries and preserve list links
- [iftech/nim-libp2p#3149](https://github.com/iftech/nim-libp2p/pull/3149) feat(quic): expose engine configuration
- [iftech/nim-libp2p#3202](https://github.com/iftech/nim-libp2p/pull/3202) refactor(Service): remove `setup` method
- [iftech/nim-libp2p#3207](https://github.com/iftech/nim-libp2p/pull/3207) test(discovery): hardening assertion
- [iftech/nim-libp2p#3198](https://github.com/iftech/nim-libp2p/pull/3198) test: add `expectMsg` and `expectMsgContains`
- [iftech/nim-lsquic#176](https://github.com/iftech/nim-lsquic/pull/176) ci(review): fix workflow link
- [iftech/nim-libp2p#3204](https://github.com/iftech/nim-libp2p/pull/3204) fix(WsTransport): WSS without static TLS credentials now raises `TransportStartError` unless AutoTLS is configured
- [iftech/nim-libp2p#3205](https://github.com/iftech/nim-libp2p/pull/3205) chore(PeerInfo): ensure `expandAddrsLock` is initialized before using it
- [iftech/nim-libp2p#3200](https://github.com/iftech/nim-libp2p/pull/3200) fix(AddressManager): re-entrant deadlock in reachability notifications
- [iftech/nim-libp2p#3193](https://github.com/iftech/nim-libp2p/pull/3193) chore(autotls): public IP addres set when issuing cert
- [iftech/nim-libp2p#3183](https://github.com/iftech/nim-libp2p/pull/3183) fix(autotls): fail to start WS transport when cert is not ready
- [iftech/nim-libp2p#3182](https://github.com/iftech/nim-libp2p/pull/3182) fix(autotls): expiry parsing using RFC 3339
- [iftech/nim-libp2p#3181](https://github.com/iftech/nim-libp2p/pull/3181) fix(autotls): bearer reissue path
- [iftech/nim-libp2p#3186](https://github.com/iftech/nim-libp2p/pull/3186) fix(connmanager): retry watermark trims on a timer
- [iftech/nim-libp2p#3196](https://github.com/iftech/nim-libp2p/pull/3196) fix(test): make gossipsub invalid-message scoring test immune to extra heartbeats
- [iftech/nim-libp2p#3189](https://github.com/iftech/nim-libp2p/pull/3189) feat(cbind): add kad_wait_bootstrap
- [iftech/nim-libp2p#3185](https://github.com/iftech/nim-libp2p/pull/3185) fix(kad): restore liveness loop fix reverted by #3179
- [iftech/nim-libp2p#3180](https://github.com/iftech/nim-libp2p/pull/3180) fix(kad): let probed peers rotate full buckets
- [logos-co/logos-libp2p-module#111](https://github.com/logos-co/logos-libp2p-module/pull/111) chore: shrink flake.lock from 450k to 17k lines
- [iftech/roadmap#536](https://github.com/iftech/roadmap/pull/536) feat(p2p): nimbus downstream CI commitment for 2026q4
- [status-im/nimbus-eth2#9240](https://github.com/status-im/nimbus-eth2/pull/9240) chore: bump nim-lsquic
- [iftech/nim-libp2p#3229](https://github.com/iftech/nim-libp2p/pull/3229) fix(mplex): await reset writes during channel cleanup
- [iftech/nim-lsquic#178](https://github.com/iftech/nim-lsquic/pull/178) chore(lsquic): update vendored dependency
- [iftech/nim-lsquic#179](https://github.com/iftech/nim-lsquic/pull/179) test(lsquic): cover client address migration
- [logos-co/logos-libp2p-module#120](https://github.com/logos-co/logos-libp2p-module/pull/120) fix: bump nim-libp2p for duplicate DNS responses
- [iftech/nim-libp2p#3224](https://github.com/iftech/nim-libp2p/pull/3224) fix(nameresolving): tolerate duplicate DNS responses
- [status-im/nimbus-eth2#9204](https://github.com/status-im/nimbus-eth2/pull/9204) chore: bump nim-lsquic
- [iftech/nim-boringssl#20](https://github.com/iftech/nim-boringssl/pull/20) ci: check generated BoringSSL bindings before merging
- [iftech/nim-libp2p#3223](https://github.com/iftech/nim-libp2p/pull/3223) test: reduce timeouts
- [iftech/nim-libp2p#3222](https://github.com/iftech/nim-libp2p/pull/3222) chore(autotls): propagate cert load  error
- [iftech/nim-libp2p#3214](https://github.com/iftech/nim-libp2p/pull/3214) test: hardening assertion
- [iftech/nim-libp2p#3209](https://github.com/iftech/nim-libp2p/pull/3209) test: add suite timeout
- [iftech/nim-libp2p#3241](https://github.com/iftech/nim-libp2p/pull/3241) test(dialer): improve cancellation test
- [iftech/nim-libp2p#3239](https://github.com/iftech/nim-libp2p/pull/3239) chore(builders): return error result insted of Defect
- [iftech/nim-libp2p#3232](https://github.com/iftech/nim-libp2p/pull/3232) feat(autotls): certificate renewal propagation
- [iftech/nim-libp2p#3234](https://github.com/iftech/nim-libp2p/pull/3234) fix(autotls): using PEM leaf certificate’s X.509 notAfter for expiry time
- [iftech/nim-libp2p#3249](https://github.com/iftech/nim-libp2p/pull/3249) fix(kad): close inbound RPC streams on shutdown
- [iftech/nim-libp2p#3244](https://github.com/iftech/nim-libp2p/pull/3244) ci: bump workflow timeout
- [iftech/nim-libp2p#3240](https://github.com/iftech/nim-libp2p/pull/3240) fix: mapper-removal races in PeerInfo and AddressManager
- [iftech/nim-libp2p#3242](https://github.com/iftech/nim-libp2p/pull/3242) chore(Switch): adds convenience overloads
- [iftech/lsquic#3](https://github.com/iftech/lsquic/pull/3) fix(conn): send keepalive PINGs when no stream is open - #2
- [iftech/nim-lsquic#181](https://github.com/iftech/nim-lsquic/pull/181) fix: keep QUIC connections without streams alive
- [iftech/nim-libp2p#3245](https://github.com/iftech/nim-libp2p/pull/3245) fix(upgrade): export chronicles from muxedupgrade
- [iftech/nim-libp2p#3212](https://github.com/iftech/nim-libp2p/pull/3212) chore(dial): benchmark dial time against stalled addresses
- [iftech/nim-libp2p#3228](https://github.com/iftech/nim-libp2p/pull/3228) test(transports): cancel tests for upgrade, memory and tor
- [iftech/nim-libp2p#3230](https://github.com/iftech/nim-libp2p/pull/3230) test(crypto): malformed DER for minasn1, ecnist and rsa
- [iftech/nim-libp2p#3227](https://github.com/iftech/nim-libp2p/pull/3227) test(multiformat): cover decode error paths
- [iftech/nim-libp2p#3226](https://github.com/iftech/nim-libp2p/pull/3226) test: malformed protobuf and key protobuf decoding
- [iftech/nim-libp2p#3211](https://github.com/iftech/nim-libp2p/pull/3211) chore(metrics): dial race and backoff metrics
- [iftech/nim-libp2p#3210](https://github.com/iftech/nim-libp2p/pull/3210) chore(rsa): delete uncompilable hex-string `init`
- [iftech/nim-libp2p#3201](https://github.com/iftech/nim-libp2p/pull/3201) feat(service-disco): advertise caller-supplied XPRs, not the node's own record
- [iftech/nim-lsquic#183](https://github.com/iftech/nim-lsquic/pull/183) fix(endpoint): normalize mapped IPv4 peers when draining UDP
- [iftech/nim-lsquic#182](https://github.com/iftech/nim-lsquic/pull/182) chore: bump version from 0.11.0 to 0.11.1
- [iftech/nim-libp2p#3265](https://github.com/iftech/nim-libp2p/pull/3265) chore(quic): bump nim-lsquic to v0.11.2
- [status-im/nimbus-eth2#9283](https://github.com/status-im/nimbus-eth2/pull/9283) chore: bump nim-lsquic
- [iftech/nim-libp2p#3260](https://github.com/iftech/nim-libp2p/pull/3260) test: consolidate redundant unit test fixtures
- [iftech/nim-libp2p#3261](https://github.com/iftech/nim-libp2p/pull/3261) chore(ci): remove Codecov integration
- [iftech/nim-lsquic#184](https://github.com/iftech/nim-lsquic/pull/184) ci: review workflow update
- [iftech/nim-libp2p#3277](https://github.com/iftech/nim-libp2p/pull/3277) chore: fix broken links
- [iftech/nim-libp2p#3266](https://github.com/iftech/nim-libp2p/pull/3266) chore: remove minprotobuf
- [iftech/nim-libp2p#3264](https://github.com/iftech/nim-libp2p/pull/3264) test: bump timeout for gossipsub heartbeat component test
- [iftech/nim-libp2p#3043](https://github.com/iftech/nim-libp2p/pull/3043) fix(gossipsub): track in-flight IWANT requests
- [iftech/nim-libp2p#3016](https://github.com/iftech/nim-libp2p/pull/3016) fix(gossipsub): cancel a queued relay when the peer already has the message
- [iftech/nim-libp2p#3213](https://github.com/iftech/nim-libp2p/pull/3213) fix(pubsub): record PRUNE backoff outside the mesh and for backoff 0
- [iftech/nim-libp2p#3231](https://github.com/iftech/nim-libp2p/pull/3231) test: fault-stream helper for kad and service discovery error paths
- [iftech/nim-lsquic#180](https://github.com/iftech/nim-lsquic/pull/180) fix(engine): disable the lsquic no-progress timeout by default
- [iftech/nim-libp2p#3243](https://github.com/iftech/nim-libp2p/pull/3243) fix(multistream): allow reads after half-close on optimistic streams
- [iftech/nim-libp2p#3258](https://github.com/iftech/nim-libp2p/pull/3258) fix(service-discovery): no .get() on an optional ticket wait
- [iftech/nim-libp2p#3257](https://github.com/iftech/nim-libp2p/pull/3257) fix(crypto): reject an empty EC public key
- [iftech/nim-libp2p#3281](https://github.com/iftech/nim-libp2p/pull/3281) fix(kad): narrow getProviders raises to CancelledError
- [iftech/nim-libp2p#3263](https://github.com/iftech/nim-libp2p/pull/3263) fix(identify): send the configured proto version
- [iftech/nim-libp2p#3165](https://github.com/iftech/nim-libp2p/pull/3165) fix(pubsub): retry a failed send stream open
- [iftech/nim-libp2p#3282](https://github.com/iftech/nim-libp2p/pull/3282) chore(kad): return LPResult from ping
- [iftech/nim-libp2p#3285](https://github.com/iftech/nim-libp2p/pull/3285) chore(result): const error causes
- [iftech/nim-libp2p#3286](https://github.com/iftech/nim-libp2p/pull/3286) chore(result): TLS certificate parse returns Result
- [iftech/roadmap#542](https://github.com/iftech/roadmap/pull/542) fix(p2p): Result PR list, end-date and nim-libp2p repo links
- [iftech/nim-libp2p#3251](https://github.com/iftech/nim-libp2p/pull/3251) chore(results): one shape for every err call site
- [iftech/nim-libp2p#3334](https://github.com/iftech/nim-libp2p/pull/3334) test: remove superfluous tests and fix tests that could not fail
- [iftech/nim-lsquic#186](https://github.com/iftech/nim-lsquic/pull/186) chore(lsquic): update upstream and bump version to 0.11.3
- [iftech/nim-libp2p#3302](https://github.com/iftech/nim-libp2p/pull/3302) feat(opt): compare options with plain values
- [status-im/nimbus-eth2#9340](https://github.com/status-im/nimbus-eth2/pull/9340) chore: bump nim-libp2p and nim-boringssl
- [iftech/nim-libp2p#3313](https://github.com/iftech/nim-libp2p/pull/3313) refactor(transport): retry recoverable accept failures internally
- [iftech/nim-libp2p#3301](https://github.com/iftech/nim-libp2p/pull/3301) fix(crypto): adjust shuffle index sampling
- [iftech/nim-libp2p#3299](https://github.com/iftech/nim-libp2p/pull/3299) fix(gossipsub): use configured PX acceptance threshold
- [iftech/nim-libp2p#3321](https://github.com/iftech/nim-libp2p/pull/3321) chore(deps): update nim-boringssl to 0.0.14
- [iftech/nim-boringssl#25](https://github.com/iftech/nim-boringssl/pull/25) chore(boringssl): update submodule and bindings
- [iftech/boringssl#11](https://github.com/iftech/boringssl/pull/11) chore: sync BoringSSL upstream
- [iftech/nim-libp2p#3294](https://github.com/iftech/nim-libp2p/pull/3294) fix(tor): align accept handling with TCP
- [iftech/nim-libp2p#3295](https://github.com/iftech/nim-libp2p/pull/3295) fix(pubsub): initialize message sequence counters
- [iftech/nim-libp2p#3292](https://github.com/iftech/nim-libp2p/pull/3292) fix(protobuf): enforce duration bounds
- [iftech/nim-libp2p#3290](https://github.com/iftech/nim-libp2p/pull/3290) fix(asn1): validate one-byte bit string length
- [iftech/nim-libp2p#3289](https://github.com/iftech/nim-libp2p/pull/3289) fix(asn1): refine length validation
- [iftech/nim-libp2p#3300](https://github.com/iftech/nim-libp2p/pull/3300) fix(wstransport): validate dial hostnames
- [iftech/nim-libp2p#3291](https://github.com/iftech/nim-libp2p/pull/3291) fix(cid): validate decoded input
- [iftech/nim-libp2p#3298](https://github.com/iftech/nim-libp2p/pull/3298) fix(multihash): refine digest comparison
- [iftech/nim-libp2p#3296](https://github.com/iftech/nim-libp2p/pull/3296) fix(crypto): bound RSA public key parameters
- [iftech/nim-libp2p#3293](https://github.com/iftech/nim-libp2p/pull/3293) fix(dialer): refine dnsaddr result selection
- [iftech/nim-libp2p#3336](https://github.com/iftech/nim-libp2p/pull/3336) chore: delete .opencodereview/rule.json
- [iftech/nim-libp2p#3314](https://github.com/iftech/nim-libp2p/pull/3314) chore: utilize `stepsAsync`
- [iftech/nim-libp2p#3305](https://github.com/iftech/nim-libp2p/pull/3305) fix(tests): copy lent loop variable before asyncTest closure in test_ping
- [iftech/nim-libp2p#3284](https://github.com/iftech/nim-libp2p/pull/3284) fix(kad): cap provider addresses and record keys
- [litespeedtech/lsquic#699](https://github.com/litespeedtech/lsquic/pull/699) Fix: send keepalive PINGs when no stream is open
- [iftech/nim-libp2p#3322](https://github.com/iftech/nim-libp2p/pull/3322) fix(tests): define accept retry tests with a template for Nim devel
- [iftech/nim-libp2p#3306](https://github.com/iftech/nim-libp2p/pull/3306) chore(cbind): complete release waiters before stop
- [iftech/nim-libp2p#3315](https://github.com/iftech/nim-libp2p/pull/3315) fix(identify): cap addresses and protocols per message
- [iftech/nim-libp2p#3312](https://github.com/iftech/nim-libp2p/pull/3312) fix(switch): restore listen addresses after a failed start
- [iftech/nim-libp2p#3317](https://github.com/iftech/nim-libp2p/pull/3317) perf(zeroqueue): copy partial reads in place
- [iftech/nim-libp2p#3354](https://github.com/iftech/nim-libp2p/pull/3354) refactor(protocol): move setup into constructors
- [iftech/nim-libp2p#3297](https://github.com/iftech/nim-libp2p/pull/3297) fix(gossipsub): normalize bandwidth timing estimates
- [logos-co/nim-libp2p-mix#65](https://github.com/logos-co/nim-libp2p-mix/pull/65) fix(tag-manager): fail closed at replay cache capacity
- [logos-co/nim-libp2p-mix#66](https://github.com/logos-co/nim-libp2p-mix/pull/66) fix(mix): correct codec decoding and reply lifecycle
- [iftech/nim-libp2p#3338](https://github.com/iftech/nim-libp2p/pull/3338) chore: deprecated compile warnings to error
- [iftech/nim-libp2p#3340](https://github.com/iftech/nim-libp2p/pull/3340) chore: remove copilot-instructions.md
- [iftech/nim-libp2p#3330](https://github.com/iftech/nim-libp2p/pull/3330) fix(autonat): cancel and await in-flight probes on stop
- [iftech/nim-libp2p#3316](https://github.com/iftech/nim-libp2p/pull/3316) fix(rdv): replace a repeat registration in place
- [iftech/nim-libp2p#3333](https://github.com/iftech/nim-libp2p/pull/3333) fix(cbind): time out stream reads and allow one read per stream
- [iftech/nim-libp2p#3328](https://github.com/iftech/nim-libp2p/pull/3328) fix: four flaky CI tests and a silent nasm install failure
- [iftech/nim-libp2p#3332](https://github.com/iftech/nim-libp2p/pull/3332) chore(kad): store provider expiry as wall-clock time
- [iftech/nim-libp2p#3331](https://github.com/iftech/nim-libp2p/pull/3331) fix(autonat): reset reachability state on stop
- [iftech/nim-libp2p#3392](https://github.com/iftech/nim-libp2p/pull/3392) ci: keep the Actions cache under its 10 GB limit
- [iftech/nim-libp2p#3377](https://github.com/iftech/nim-libp2p/pull/3377) fix(relay): default client circuits to Mplex and Yamux without configured muxers
- [logos-co/nim-libp2p-mix#69](https://github.com/logos-co/nim-libp2p-mix/pull/69) fix(mix): consume reply SURBs independently
- [iftech/nim-libp2p#3255](https://github.com/iftech/nim-libp2p/pull/3255) feat(gossipsub): add per-priority outbound byte budgets
- [iftech/nim-libp2p#3341](https://github.com/iftech/nim-libp2p/pull/3341) feat(waggle): add object-piece dissemination and Rust interoperability
- [iftech/nim-libp2p#3399](https://github.com/iftech/nim-libp2p/pull/3399) ci: pin nim-lint
- [iftech/nim-libp2p#3396](https://github.com/iftech/nim-libp2p/pull/3396) fix(autotls): separate address discovery timeout from certificate startup deadline
- [iftech/nim-libp2p#3393](https://github.com/iftech/nim-libp2p/pull/3393) test: build with ` -d:nimNoLentIterators`
- [iftech/nim-libp2p#3395](https://github.com/iftech/nim-libp2p/pull/3395) chore(build): promote `CondTrue` hints to errors
- [iftech/nim-libp2p#3394](https://github.com/iftech/nim-libp2p/pull/3394) test: stabilize AutoTLS certificate failure test on slow CI runners
- [iftech/nim-libp2p#3387](https://github.com/iftech/nim-libp2p/pull/3387) test: improve execution time for longest executing tests
- [iftech/nim-libp2p#3383](https://github.com/iftech/nim-libp2p/pull/3383) test: bump default test timeout to 20sec
- [iftech/nim-libp2p#3382](https://github.com/iftech/nim-libp2p/pull/3382) chore(PeerIdAuth): minor improvments
- [iftech/nim-libp2p#3380](https://github.com/iftech/nim-libp2p/pull/3380) chore(switch)!: remove `add(Service)`
- [iftech/nim-libp2p#3381](https://github.com/iftech/nim-libp2p/pull/3381) test: fix priority queue test compilation
- [libp2p/test-plans#873](https://github.com/libp2p/test-plans/pull/873) fix: pin node-version to v24
- [iftech/nim-libp2p#3368](https://github.com/iftech/nim-libp2p/pull/3368) chore(deps): bump `protobuf_serialization` to v0.6.2
- [iftech/nim-libp2p#3248](https://github.com/iftech/nim-libp2p/pull/3248) feat(autotls): state storage
- [iftech/nim-libp2p#3372](https://github.com/iftech/nim-libp2p/pull/3372) fix(autonat): v1 server refuses a dial when its dial slot is busy
- [iftech/nim-libp2p#3376](https://github.com/iftech/nim-libp2p/pull/3376) feat(hpservice): cap direct dials and drop forceDial
- [iftech/nim-libp2p#3374](https://github.com/iftech/nim-libp2p/pull/3374) fix(autorelay): cancel the losing wait in the relay loop
- [iftech/nim-libp2p#3373](https://github.com/iftech/nim-libp2p/pull/3373) fix(relay): raise on a write past the relay data limit
- [iftech/nim-libp2p#3375](https://github.com/iftech/nim-libp2p/pull/3375) perf(kad): hash each key once in findClosest
- [iftech/nim-libp2p#3360](https://github.com/iftech/nim-libp2p/pull/3360) fix(nat): mount the relay client that hole punching uses
- [iftech/nim-libp2p#3358](https://github.com/iftech/nim-libp2p/pull/3358) fix(relay): reject reservations that expire more than 24 h ahead
- Fixed duplicate messages in the automated workflow.
- Extended the review tool to test files and added Radek to its allowed list.
- [iftech/nim-libp2p#3422](https://github.com/iftech/nim-libp2p/pull/3422) fix(pubsub): back off budget-rejected and short-lived streams
- [iftech/nim-libp2p#3421](https://github.com/iftech/nim-libp2p/pull/3421) fix(gossipsub): validate topic stream byte budgets
- [iftech/nim-libp2p#3412](https://github.com/iftech/nim-libp2p/pull/3412) chore(build): require Nim 2.2.6 and default to 2.2.14
- [iftech/nim-libp2p#3420](https://github.com/iftech/nim-libp2p/pull/3420) fix(kademlia): count valid records toward get-value quorum
- [iftech/nim-lsquic#187](https://github.com/iftech/nim-lsquic/pull/187) chore(build): require Nim 2.2.6 and test 2.2.14
- [iftech/nim-libp2p#3408](https://github.com/iftech/nim-libp2p/pull/3408) fix(peerid): align parsing with key-derived size limits
- [libp2p/test-plans#871](https://github.com/libp2p/test-plans/pull/871) feat(transport-interop): add nim-libp2p v2.4.1
- [iftech/nim-libp2p#3385](https://github.com/iftech/nim-libp2p/pull/3385) feat(nameresolving): bound and expand composed DNS multiaddresses
- [iftech/nim-libp2p#3384](https://github.com/iftech/nim-libp2p/pull/3384) feat(nameresolving): add system resolver worker pool and factory
- [iftech/nim-libp2p#3379](https://github.com/iftech/nim-libp2p/pull/3379) feat(nameresolving): add system DNS discovery
- [fix(gossipsub): share outbound queue limits across streams](https://github.com/iftech/nim-libp2p/pull/3463)
- [feat(connmanager): add an optional outbound connection reserve](https://github.com/iftech/nim-libp2p/pull/3466)
- [ci: allow pinning Nimbus revision for comparison tests](https://github.com/iftech/nim-libp2p/pull/3475)
- [fix(autonatv2): require agreement before marking addresses unreachable](https://github.com/iftech/nim-libp2p/pull/3467)
- [fix(kademlia): limit reply address processing](https://github.com/iftech/nim-libp2p/pull/3449)
- [fix(service-discovery): domain-separate ticket signatures](https://github.com/iftech/nim-libp2p/pull/3462)
- [fix(pubsub): clear pending message state on cancellation](https://github.com/iftech/nim-libp2p/pull/3450)
- [fix(gossipsub): refresh scores for receive-only peers](https://github.com/iftech/nim-libp2p/pull/3448)
- [perf(multiaddress): traverse slices in one pass](https://github.com/iftech/nim-libp2p/pull/3447)
- [chore: update BoringSSL submodule and bindings](https://github.com/iftech/nim-boringssl/pull/29)
- [test(fiat): validate upstream P-256 Windows fallback](https://github.com/iftech/nim-boringssl/pull/27)
- [chore: sync BoringSSL upstream](https://github.com/iftech/boringssl/pull/14)
- [fix(multistream): copy loop value before async capture](https://github.com/iftech/nim-libp2p/pull/3428)
- [fix(bytesview): use inclusive slice bounds](https://github.com/iftech/nim-libp2p/pull/3430)
- [fix: update lsquic lockfile to 0.11.3](https://github.com/iftech/nim-libp2p/pull/3426)
- [fix(peerstore): deduplicate addresses and retain maximum confidence](https://github.com/iftech/nim-libp2p/pull/3453)
- [feat(AddressBook): normalized duplicates preserve timestamps and skip notifications](https://github.com/iftech/nim-libp2p/pull/3442)
- [chore(PeerStore): cosmetics](https://github.com/iftech/nim-libp2p/pull/3443)
- [test: fix lent iterator](https://github.com/iftech/nim-libp2p/pull/3441)
- [feat(kad): separate getValue error when no peer replied](https://github.com/iftech/nim-libp2p/pull/3469)
- [fix: verify signed envelope signature once](https://github.com/iftech/nim-libp2p/pull/3468)
- [fix(service-disco): drop expired adverts before serving and scoring](https://github.com/iftech/nim-libp2p/pull/3476)
- [fix(signed_envelope): keep the payload decode error in EnvelopeError](https://github.com/iftech/nim-libp2p/pull/3477)
- [feat(kad): putValue returns the number of peers that stored the value](https://github.com/iftech/nim-libp2p/pull/3439)
- [test(kad): read provider state through helpers](https://github.com/iftech/nim-libp2p/pull/3461)
- [feat(cbind): service discovery config](https://github.com/iftech/nim-libp2p/pull/3437)
- [feat(cbind): return signed record bytes from service discovery lookup](https://github.com/iftech/nim-libp2p/pull/3470)
- [fix(service-disco): spec-shaped advertise and lookup overloads](https://github.com/logos-co/logos-libp2p-module/pull/131)
- [chore(cbind): config unit tests and an FFI contract test](https://github.com/iftech/nim-libp2p/pull/3444)
- [fix(cbind): drop events when the FFI event queue is full](https://github.com/iftech/nim-libp2p/pull/3446)
- [feat: reason on not_responding and responding events](https://github.com/logos-messaging/nim-ffi/pull/272)
- [feat(codegen/cpp): per-call timeout and a progress callback](https://github.com/logos-messaging/nim-ffi/pull/267)
- [fix: skip the liveness check once the event queue is torn down](https://github.com/logos-messaging/nim-ffi/pull/277)
- [fix(events): drop and count on event-queue overflow instead of refusing requests](https://github.com/logos-messaging/nim-ffi/pull/263)
- [refactor(codegen/rust): emit the Rust crate from template files](https://github.com/logos-messaging/nim-ffi/pull/262)
- [fix: keep C++ and Rust listener handlers alive while a callback can run](https://github.com/logos-messaging/nim-ffi/pull/253)
- [fix: build with --ic:on on Nim 2.4](https://github.com/logos-messaging/nim-ffi/pull/256)
- [fix: a failed callback-mode ctor gives its pool slot back](https://github.com/logos-messaging/nim-ffi/pull/252)
- [iftech/nim-libp2p#3569](https://github.com/iftech/nim-libp2p/pull/3569) refactor(address-manager): refine observed address handling
- [iftech/nim-libp2p#3564](https://github.com/iftech/nim-libp2p/pull/3564) fix(dcutr): restrict hole punching to relayed peers
- [iftech/nim-libp2p#3570](https://github.com/iftech/nim-libp2p/pull/3570) perf(pubsub): skip message ID generation for unsubscribed topics
- [iftech/nim-libp2p#3566](https://github.com/iftech/nim-libp2p/pull/3566) fix(rendezvous): bound registration storage
- [iftech/nim-libp2p#3571](https://github.com/iftech/nim-libp2p/pull/3571) perf(gossipsub): avoid copying backoff tables
- [iftech/nim-libp2p#3572](https://github.com/iftech/nim-libp2p/pull/3572) fix(multistream): bound optimistic close wait
- [iftech/nim-libp2p#3565](https://github.com/iftech/nim-libp2p/pull/3565) fix(muxers): reset streams after handler returns
- [iftech/nim-libp2p#3563](https://github.com/iftech/nim-libp2p/pull/3563) fix(multiaddress): cap address length and component count
- [iftech/nim-libp2p#3541](https://github.com/iftech/nim-libp2p/pull/3541) perf(gossipsub): avoid full queue scans when cancelling relays
- [iftech/nim-libp2p#3543](https://github.com/iftech/nim-libp2p/pull/3543) fix(waggle): reclaim unused topic capacity and reserve subscriptions
- [iftech/nim-libp2p#3538](https://github.com/iftech/nim-libp2p/pull/3538) chore: make internal state private and reach it from tests via privateAccess
- [iftech/nim-libp2p#3519](https://github.com/iftech/nim-libp2p/pull/3519) fix(nameresolving): support large DNS responses with TCP fallback
- [iftech/nim-libp2p#3520](https://github.com/iftech/nim-libp2p/pull/3520) docs(protocol): clarify incoming handler stream ownership
- Confirmed that nim-lsquic supports post-quantum key exchanges.
- [iftech/nim-libp2p#3513](https://github.com/iftech/nim-libp2p/pull/3513) fix(pubsub): stop retries for peers without pubsub support
- [iftech/nim-libp2p#3514](https://github.com/iftech/nim-libp2p/pull/3514) fix(multistream): expose optimistic protocol before acknowledgement
- [iftech/nim-libp2p#3506](https://github.com/iftech/nim-libp2p/pull/3506) chore: add Anthropic OSS Scanner configuration
- [logos-co/nim-libp2p-mix#99](https://github.com/logos-co/nim-libp2p-mix/pull/99) chore(deps): bump nim-libp2p to v2.5.0
- [logos-messaging/logos-delivery#4828](https://github.com/logos-messaging/logos-delivery/pull/4828) chore(deps): remove JWT and finish libp2p 2.5 test updates
- [iftech/nim-libp2p#3568](https://github.com/iftech/nim-libp2p/pull/3568) chore: IpAddress type usage cleanups
- [iftech/nim-libp2p#3567](https://github.com/iftech/nim-libp2p/pull/3567) docs(readme): modules section update
- [iftech/nim-libp2p#3497](https://github.com/iftech/nim-libp2p/pull/3497) test: add shared cancellation wait helper
- [iftech/nim-libp2p#3561](https://github.com/iftech/nim-libp2p/pull/3561) feat(cbind): separate tcp and quic transport flags
- [iftech/nim-libp2p#3510](https://github.com/iftech/nim-libp2p/pull/3510) fix(cbind): release resets a dialed stream
- [iftech/nim-libp2p#3540](https://github.com/iftech/nim-libp2p/pull/3540) fix(service-discovery): close outbound mplex streams after reply
- [iftech/nim-libp2p#3533](https://github.com/iftech/nim-libp2p/pull/3533) test(kad): per-peer cap without network
- [iftech/nim-libp2p#3500](https://github.com/iftech/nim-libp2p/pull/3500) refactor(utils): extract BlockingPool from SystemResolver
- [iftech/nim-libp2p#3501](https://github.com/iftech/nim-libp2p/pull/3501) fix(service-disco): read limit must fit F_return ads
- [iftech/nim-libp2p#3504](https://github.com/iftech/nim-libp2p/pull/3504) fix(relay): RelayClient serves v1 hop only when circuitRelayV1 is set
- [iftech/nim-libp2p#3502](https://github.com/iftech/nim-libp2p/pull/3502) fix(relay): let a reservation holder refresh on a full relay
- [iftech/nim-libp2p#3499](https://github.com/iftech/nim-libp2p/pull/3499) fix(service-disco): keep the full waiting time as the registrar lower limit
- [fix(noise): validate responder before completing handshake](https://github.com/iftech/nim-libp2p/pull/3602)
- [fix(muxers): drop unread data after stream handlers return](https://github.com/iftech/nim-libp2p/pull/3585)
- [fix(multicodec): reject oversized wire codes on 32-bit targets](https://github.com/iftech/nim-libp2p/pull/3586)
- [refactor(peerid): use BoringSSL for table hashing](https://github.com/iftech/nim-libp2p/pull/3587)
- [feat: expose SipHash-2-4 and bump to 0.0.17](https://github.com/iftech/nim-boringssl/pull/30)
- [fix(stream): add explicit reset semantics](https://github.com/iftech/nim-lsquic/pull/188)
- [refactor(PeerInfo): add replacement types](https://github.com/iftech/nim-libp2p/pull/3599)
- [test: add `KeyPair.random()`](https://github.com/iftech/nim-libp2p/pull/3618)
- [test: add `PrivateKey.random` utils](https://github.com/iftech/nim-libp2p/pull/3605)
- [refactor: centralize address resolution in address manager](https://github.com/iftech/nim-libp2p/pull/3595)
- [fix(crypto): add explicit key copy method](https://github.com/iftech/nim-libp2p/pull/3600)
- [chore: `stripPeerId` to multiaddress file](https://github.com/iftech/nim-libp2p/pull/3601)
- [test: improve flaky DNS TCP fallback tests on Windows](https://github.com/iftech/nim-libp2p/pull/3598)
- [ci: bump test workflows timeout](https://github.com/iftech/nim-libp2p/pull/3604)
- [fix: reconnect with bootnode](https://github.com/iftech/nim-libp2p-network-lab/pull/38)
- [refactor: publish address snapshots atomically](https://github.com/iftech/nim-libp2p/pull/3594)
- [refactor: extract shared address resolution types](https://github.com/iftech/nim-libp2p/pull/3593)
- [perf(AddressManager): reduce allocations and repeated work](https://github.com/iftech/nim-libp2p/pull/3583)
- [test: fix race in incoming connection limit tests](https://github.com/iftech/nim-libp2p/pull/3573)
- [test: fix flaky DNS TCP fallback tests on Windows](https://github.com/iftech/nim-libp2p/pull/3574)
- [fix(test): bootstrap tests need two non-empty buckets](https://github.com/iftech/nim-libp2p/pull/3592)
- [ci(nimbus): retry the local testnet once](https://github.com/iftech/nim-libp2p/pull/3576)
- [chore(ci): set parallelBuild once in tests/config.nims](https://github.com/iftech/nim-libp2p/pull/3579)
- [refactor: make codecs a distinct ProtoCodec type](https://github.com/iftech/nim-libp2p/pull/3536)
- [fix(waggle): reselect subscriptions for queued sends](https://github.com/iftech/nim-libp2p/pull/3661)
- [fix(waggle): report stream admission refusals as StreamFailed](https://github.com/iftech/nim-libp2p/pull/3659)
- [fix(waggle): classify handshake transport failures correctly](https://github.com/iftech/nim-libp2p/pull/3658)
- [fix(quic): propagate stream resets to peers](https://github.com/iftech/nim-libp2p/pull/3657)
- [chore: require Nim 2.2.14](https://github.com/iftech/nim-libp2p/pull/3668)
- [fix(gossipsub): correct oversubscription prune counts](https://github.com/iftech/nim-libp2p/pull/3663)
- [fix(stream): handle reset and cleanup without initialization](https://github.com/iftech/nim-libp2p/pull/3654)
- [perf(gossipsub): optimize control RPC batching](https://github.com/iftech/nim-libp2p/pull/3603)
- [fix(gossipsub): count colocated peers by IP](https://github.com/iftech/nim-libp2p/pull/3622)
- [chore: bump version to 4.6.0](https://github.com/status-im/nim-chronos/pull/786)
- [fix(peerstore): keep disconnected peers queued after identify](https://github.com/iftech/nim-libp2p/pull/3621)
- [fix(gossipsub): release peers from stale colocation addresses](https://github.com/iftech/nim-libp2p/pull/3620)
- [fix(mplex): release channels after cancelled open](https://github.com/iftech/nim-libp2p/pull/3619)
- [ci: check package and user-agent version sync](https://github.com/status-im/nim-chronos/pull/787)
- [chore: bump libp2p to v2.5.2](https://github.com/status-im/nimbus-eth2/pull/9470)
- [chore(PeerInfo): add newUnsignedPeerInfo](https://github.com/iftech/nim-libp2p/pull/3642)
- [refactor(PeerInfo): utlize new PeerInfo types](https://github.com/iftech/nim-libp2p/pull/3627)
- [tool(lint): better config](https://github.com/iftech/nim-libp2p/pull/3645)
- [chore(pubsub.Message): improvements](https://github.com/iftech/nim-libp2p/pull/3630)
- [chore(lint): improvements](https://github.com/iftech/nim-libp2p/pull/3633)
- [docs: explain pull request title types](https://github.com/iftech/nim-libp2p/pull/3634)
- [chore: add `Switch.peerId` and `Switch.peerAddrs`](https://github.com/iftech/nim-libp2p/pull/3655)
- [ci: add nim-lint](https://github.com/iftech/nim-lsquic/pull/192)
- [ci: bump `action-install-nim` to v0.4](https://github.com/iftech/nim-libp2p/pull/3666)
- [utilize `iftech/action-install-nim`](https://github.com/status-im/nimbus-common-workflow/pull/49)
- [ci: utilize `iftech/action-install-nim`](https://github.com/iftech/nim-lsquic/pull/191)
- [ci: utilize `iftech/action-install-nim`](https://github.com/iftech/nim-libp2p/pull/3662)
- [chore(blockingpool): SharedBuf helper for variable-size payloads](https://github.com/iftech/nim-libp2p/pull/3610)
- [test(blockingpool): cover the generic pool](https://github.com/iftech/nim-libp2p/pull/3611)
- [fix(service-disco): keep lookup walking past silent buckets](https://github.com/iftech/nim-libp2p/pull/3636)
- [fix(service-disco): label message metrics with the bare type](https://github.com/iftech/nim-libp2p/pull/3672)
- [ci: stop the daily job from deleting master caches](https://github.com/iftech/nim-libp2p/pull/3650)
- [ci: faster Windows builds (Defender off, gcc -pipe)](https://github.com/iftech/nim-libp2p/pull/3651)
- [test(mplex): await stream handlers instead of polling](https://github.com/iftech/nim-libp2p/pull/3647)
- [test(rendezvous): expire registrations before deletesRegister starts](https://github.com/iftech/nim-libp2p/pull/3649)
- [test(yamux): await the stream close, not a 4 s sleep](https://github.com/iftech/nim-libp2p/pull/3648)
- [test(bufferstream): share in-memory recording and reply streams](https://github.com/iftech/nim-libp2p/pull/3643)
- [fix(dial): cap dial attempts after DNS resolve](https://github.com/iftech/nim-libp2p/pull/3641)
- [fix(autonat-v2): server sends one DialResponse per dial request](https://github.com/iftech/nim-libp2p/pull/3638)
- [fix(autonat-v1): server skips relayed addresses](https://github.com/iftech/nim-libp2p/pull/3639)
- [fix(relay): fail a relay dial without a peer id](https://github.com/iftech/nim-libp2p/pull/3640)
