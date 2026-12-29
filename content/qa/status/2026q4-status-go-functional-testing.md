---
title: Status Go Functional Testing
tags:
  - "2026q4"
  - "qa"
  - "status"
draft: false
description: Maintain status-go functional tests and expand backend coverage through status-backend.
---

`ift-ts:qa:status:2026q4-status-go-functional-testing`

## Description

Continue backend functional testing through status-backend to support Status releases and catch regressions below the desktop and mobile UI layers.

Proposed Q4 scope: the planning discussion reserves one or two backend functional-testing tasks without specifying their details.
The maintenance and coverage tasks below continue the Q3 direction; concrete scenarios and ownership remain to be defined.

## Task List

### Maintenance

* fully qualified name: `ift-ts:qa:status:2026q4-status-go-functional-testing:maintenance`
* owner: Nastya/Radek
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/14

#### Description

Maintain the status-go functional test suite as backend APIs and behavior evolve.
Investigate failing or flaky tests, update fixtures and the Python SDK where needed, and assist with test changes in pull requests.

#### Deliverables
- [status-im/status-go#7854](https://github.com/status-im/status-go/pull/7854) fix(functional): run Anvil and Foundry on the host architecture
- [status-im/status-go#7887](https://github.com/status-im/status-go/pull/7887) feat(wallet): add Sepolia WETH and refresh default token lists
- [status-im/status-go#7888](https://github.com/status-im/status-go/pull/7888) fix(functional): temp disable QUIC on the test waku fleet
- [status-im/status-go#7928](https://github.com/status-im/status-go/pull/7928) fix(ci): update import of old lang.RandomStringUtils
- [status-im/status-app#22776](https://github.com/status-im/status-app/pull/22776) fix(ci): update import of old lang.RandomStringUtils
- [status-im/status-go#7916](https://github.com/status-im/status-go/pull/7916) fix(wallet): omit relay API key on testnet
- [status-im/status-go#7965](https://github.com/status-im/status-go/pull/7965) fix(functional-tests): time out the backend health check
- [ci: go tool gotestsum](https://github.com/status-im/status-go/pull/8087)
- [test(reliability): use local fleet](https://github.com/status-im/status-go/pull/8221)

### Functional test coverage

* fully qualified name: `ift-ts:qa:status:2026q4-status-go-functional-testing:coverage`
* owner: Nastya
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/14

#### Description

Add functional tests for prioritized backend coverage gaps and new Status release behavior using status-backend.
Select concrete scenarios from the existing backlog and issues found during desktop and mobile testing, including delivery, synchronization, or send behavior where backend-level coverage is appropriate.

#### Deliverables
- [status-im/status-go#7869](https://github.com/status-im/status-go/pull/7869) test(functional): add community SDS delivery regression coverage
- [status-im/status-go#7914](https://github.com/status-im/status-go/pull/7914) test(functional): send ERC20, ERC1155, ERC720
- [status-im/status-go#7906](https://github.com/status-im/status-go/pull/7906) test: mock EFP API and cover wallet getFollowing* RPC
- [status-im/status-go#7882](https://github.com/status-im/status-go/pull/7882) test(functional): check MoonPay URL and hostname
- [status-im/status-go#7942](https://github.com/status-im/status-go/pull/7942) test(functional): cover community token mint, airdrop, and burn
- [status-im/status-go#7934](https://github.com/status-im/status-go/pull/7934) test(history): don't skip messages from while the app was closed
- [status-im/status-go#7964](https://github.com/status-im/status-go/pull/7964) test(functional): payment request tests
- [status-im/status-go#7972](https://github.com/status-im/status-go/issues/7972) threads: received THREAD_METADATA accepted without parent, role, or contacts-only checks (latent: Threads flag off in shipped builds)
- [status-im/status-go#7973](https://github.com/status-im/status-go/issues/7973) Received pins of thread messages are stored, and the user cannot unpin them
- [status-im/status-go#7974](https://github.com/status-im/status-go/issues/7974) Thread and per-chat search fail with "Chat not found" on the receiving side of a 1:1 chat
- [status-im/status-go#7975](https://github.com/status-im/status-go/issues/7975) communities: control node loses or never sends some roster deltas
- [status-im/status-go#7976](https://github.com/status-im/status-go/issues/7976) communitytokens: owner and master token deploy can keep placeholder addresses (receipt applied before rows exist)
- [status-im/status-go#7977](https://github.com/status-im/status-go/issues/7977) test: `make test-unit-race` is red on develop, so it cannot catch new races
- [status-im/status-go#7978](https://github.com/status-im/status-go/issues/7978) test(functional): run_functional_tests.sh does not wait for the Foundry contract deployment
- [status-im/status-go#7956](https://github.com/status-im/status-go/pull/7956) test(functional): functional tests thread RPCs
- [status-im/status-go#7969](https://github.com/status-im/status-go/pull/7969) test(functional): cover thread permission, reaction control and participants
- [status-im/status-go#8053](https://github.com/status-im/status-go/pull/8053) test(functional): cover muted thread behavior
- [test(functional): cover sharing a thread URL and parsing it back](https://github.com/status-im/status-go/pull/8091)
- [test(functional): cover thread section unread and thread URL RPC](https://github.com/status-im/status-go/pull/8083)
- [test(functional): cover community membership gated by SNT and an admin token](https://github.com/status-im/status-go/pull/8081)
- [test(functional): extend keycard tests coverage](https://github.com/status-im/status-go/pull/8062)
- [status-im/status-go#8112](https://github.com/status-im/status-go/pull/8112) test(functional): keep the full root text when a thread name is not present
- [status-im/status-go#8107](https://github.com/status-im/status-go/pull/8107) test(functional): extend wakuext thread coverage for permissions, follow, and section unread
- [test(functional): self chat test](https://github.com/status-im/status-go/pull/8148)
- [tests: defer sends and close accounts](https://github.com/status-im/status-go/pull/8178)
- [test(functional): cover community SDS periodic sync and hash-fetch recovery](https://github.com/status-im/status-go/pull/8177)
- [test(functional): keep ENS register pending until the block is mined](https://github.com/status-im/status-go/pull/8230)
- [test(functional): start thread from album](https://github.com/status-im/status-go/pull/8218)
- [test: cover recent wallet, ENS, pairing, and DNS changes](https://github.com/status-im/status-go/pull/8255)
