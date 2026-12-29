---
title: Status QA Desktop
tags:
  - "2026q4"
  - "qa"
  - "status"
draft: false
description: Support Status Desktop releases, maintain automated tests, and expand feature and performance coverage.
---

`ift-ts:qa:status:2026q4-status-qa-desktop`

## Description

Collaborate with the Status team on manual and automated QA for ongoing Desktop releases, including at least 2.40 and 2.41.
Maintain the existing test suite and expand coverage for new features as release scope becomes clear.
Keep feature automation flexible as priorities and delivery dates change; select concrete scenarios with the Status team as the automation backlog is clarified.
Continue Windows performance testing. macOS and Linux performance work remains tentative, subject to infrastructure availability and prioritization.

## Task List

### Release Testing

* fully qualified name: `ift-ts:qa:status:2026q4-status-qa-desktop:release-testing`
* owner: Nastya
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/14

#### Description

Support ongoing Status Desktop releases, including at least 2.40 and 2.41, with exploratory testing, regression testing, and validation of new features.
Report bugs and release risks and verify fixes with the Status team.

#### Deliverables
- [status-im/status-app#22603](https://github.com/status-im/status-app/pull/22603) fix(wallet): keep the derived account address inside its field
- [status-im/status-app#22604](https://github.com/status-im/status-app/issues/22604) Race condition when balances arrive before the token catalog is ready leads to token list staying empty / loading
- [status-im/status-app#22888](https://github.com/status-im/status-app/issues/22888) Activity centre panel animation is slow
- [status-im/status-go#7946](https://github.com/status-im/status-go/pull/7946) fix: wait for a community token row before applying its deploy receipt
- [status-im/status-app#22905](https://github.com/status-im/status-app/issues/22905) Deterministic handling of community token deploy receipts (remove retry race)
- [status-im/status-app#22875](https://github.com/status-im/status-app/pull/22875) chore(@qml): fix http stats test
- [status-im/status-app#22863](https://github.com/status-im/status-app/issues/22863) Erase all notifications and delete individual notification in Activity Centre
- [status-im/status-app#22993](https://github.com/status-im/status-app/pull/22993) chore: update status-go version
- [status-im/status-go#7980](https://github.com/status-im/status-go/pull/7980) feat(bridge): support float for bridge quotes
- [status-im/status-app#23042](https://github.com/status-im/status-app/pull/23042) fix(communities): save minted token artwork with a Windows path
- [status-im/status-app#23041](https://github.com/status-im/status-app/issues/23041) Windows: minted collectible is not saved because the image path starts with /
- [status-im/status-app#23055](https://github.com/status-im/status-app/issues/23055) Wrong password / wrong PIN validation is gone
- [status-im/status-app#23047](https://github.com/status-im/status-app/issues/23047) Wallet settings main view is blank after opening it from Profile (flaky)
- [status-im/status-app#23046](https://github.com/status-im/status-app/issues/23046) Send message button does nothing if emoji conversion throws an error
- [status-im/status-app#23392](https://github.com/status-im/status-app/issues/23392) \[SWAPs\] Migrate to Quote v3 Relay endpoints
- [status-im/status-app#23358](https://github.com/status-im/status-app/pull/23358) fix(threads): back from main-pane thread uses correct parent chat id
- [status-im/status-app#23225](https://github.com/status-im/status-app/issues/23225) Threads: Replies tab stays disabled after a thread reply
- [Wallet History tab stays on the skeleton (does not load)](https://github.com/status-im/status-app/issues/23518)
- [SIGSEGV: Illegal storage access when opening Messages after local pairing with message restore](https://github.com/status-im/status-app/issues/22315)
- [SIGSEGV on Discover Communities when most curated communities are unknown (including featured)](https://github.com/status-im/status-app/issues/22444)
- [test_spellingMenu_extensionClearsEntireUnderline fails from time to time](https://github.com/status-im/status-app/issues/23634)
- [Settings sync right after local pairing is sent without a prekey bundle and never applied on the paired device](https://github.com/status-im/status-app/issues/23606)
- [SIGSEGV: read from nil while loading fees if test.eth-rpc.status.im is down](https://github.com/status-im/status-app/issues/23577)
- [Windows benchmark pushes to status-app-benchmarks rejected because of unsigned commits](https://github.com/status-im/infra-ci/issues/299)
- [EFP feature](https://github.com/status-im/status-app/issues/20618)
- [Private Transactions POC](https://github.com/status-im/status-app/issues/19700)
- [Community member sees "You don’t have permission to view this channel." on unrestricted #general](https://github.com/status-im/status-app/issues/23780)
- [feat(i18n): add Belarusian](https://github.com/status-im/status-app/pull/23781)

### Maintenance

* fully qualified name: `ift-ts:qa:status:2026q4-status-qa-desktop:maintenance`
* owner: Nastya
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/14

#### Description

Investigate and fix failing nightly tests, address flaky scenarios, and keep the suite compatible with Status Desktop changes.
Assist developers with test changes in pull requests.

#### Deliverables
- [status-im/status-app#22623](https://github.com/status-im/status-app/pull/22623) chore(@e2e): skip destroyed community nav buttons after leave
- [status-im/status-app#22756](https://github.com/status-im/status-app/pull/22756) Revert "fix(chat): mark messages read when the newest one is on screen"
- [status-im/status-app#22736](https://github.com/status-im/status-app/pull/22736) fix(@e2e): record a CPU/RAM sample when a benchmark action finishes before the sampler thread
- [status-im/market-proxy#84](https://github.com/status-im/market-proxy/pull/84) feat: add base sepolia WETH to token list
- [status-im/market-proxy#83](https://github.com/status-im/market-proxy/pull/83) feat: add sepolia WETH to token list
- [status-im/status-app#22695](https://github.com/status-im/status-app/pull/22695) chore(@e2e): fix sign modal test reference
- [status-im/status-app#22654](https://github.com/status-im/status-app/pull/22654) fix(e2e): wait for link preview instead of failing on slow unfurl
- [status-im/status-app#22653](https://github.com/status-im/status-app/pull/22653) fix(chat): mark messages read when the newest one is on screen
- [status-im/status-app#22843](https://github.com/status-im/status-app/pull/22843) chore: update status-go version for cherry-picks from 2.39.1
- [status-im/status-app#22827](https://github.com/status-im/status-app/pull/22827) chore(@ci): bump tests timeout for nix linux job
- [status-im/status-app#22820](https://github.com/status-im/status-app/pull/22820) chore(@e2e): fix history records verification for keycard transactions tests
- [status-im/status-app#22817](https://github.com/status-im/status-app/pull/22817) chore: update status-go version
- [alexjba/sds-go-bindings#1](https://github.com/alexjba/sds-go-bindings/pull/1) test: run wrap/unwrap against libsds built with the iOS memory manager
- [status-im/status-app#22918](https://github.com/status-im/status-app/pull/22918) tests: fix payment request
- [status-im/status-app#22930](https://github.com/status-im/status-app/pull/22930) chore(@e2e): fix benchmarks script to correctly push to repo
- [status-im/status-app#22916](https://github.com/status-im/status-app/pull/22916) chore(@e2e): fix network selection
- [status-im/status-app#22890](https://github.com/status-im/status-app/pull/22890) test(e2e): align emoji reads with StatusEmoji and pick from catalog
- [status-im/status-app#22995](https://github.com/status-im/status-app/pull/22995) tests: move settings sync view verifications to QML
- [status-im/status-app#22978](https://github.com/status-im/status-app/pull/22978) chore(@e2e): network selector regression fix
- [status-im/status-app#22954](https://github.com/status-im/status-app/pull/22954) chore(@e2e): fix for nightly failures
- [status-im/status-app#22959](https://github.com/status-im/status-app/pull/22959) chore(@e2e): benchmark tests fixes
- [status-im/status-app#23084](https://github.com/status-im/status-app/pull/23084) fix(e2e): unlock Secret Service for linux tests
- [status-im/status-app#23058](https://github.com/status-im/status-app/issues/23058) Keycard: Move profile to Keycard blocked — Stay logged in credential delete fails (Secret Service unavailable)
- [chore(@e2e): migrate tests to Squish 9.3](https://github.com/status-im/status-app/pull/23148)
- [status-im/status-app#23391](https://github.com/status-im/status-app/pull/23391) chore(@e2e): inspector colors and Relay bridge direction
- [status-im/status-app#23357](https://github.com/status-im/status-app/pull/23357) ci: add nightly jobs for e2e
- [status-im/status-app#23353](https://github.com/status-im/status-app/pull/23353) ci: make linux required
- [status-im/status-app#23281](https://github.com/status-im/status-app/pull/23281) ci(e2e): run the critical desktop suite on GitHub Actions
- [status-im/status-app#23275](https://github.com/status-im/status-app/pull/23275) fix(@e2e): scroll by a fixed step instead of the clipped global offset
- [status-im/status-app#23257](https://github.com/status-im/status-app/pull/23257) tests: e2e own driver
- [status-im/status-app#23248](https://github.com/status-im/status-app/pull/23248) test(e2e): run the desktop suite without Squish
- [status-im/status-app#23247](https://github.com/status-im/status-app/pull/23247) fix(e2e): wait for the browser start page before typing an address
- [status-im/status-app#23363](https://github.com/status-im/status-app/issues/23363) \[QA - Desktop\] Open with: what to test in 2.40
- [ci(e2e): run the nightly Windows benchmark on the commit that built it](https://github.com/status-im/status-app/pull/23525)
- [chore(@e2e): add summary of existing tests](https://github.com/status-im/status-app/pull/23532)
- [tests(@e2e): bring back transaction tests (except Relay-based)](https://github.com/status-im/status-app/pull/23522)
- [chore(@e2e): cross platform fixes for nightly run](https://github.com/status-im/status-app/pull/23483)
- [fix(e2e): set an author on the benchmark publish commit](https://github.com/status-im/status-app/pull/23486)
- [test(e2e): pass a bare test name to the manual workflow as -k](https://github.com/status-im/status-app/pull/23453)
- [ci(e2e): multi-platform nightly, manual runs, and reusable test inputs](https://github.com/status-im/status-app/pull/23415)
- [chore(@e2e): update locator for threads names](https://github.com/status-im/status-app/pull/23428)
- [chore(@e2e): fix failure summary script](https://github.com/status-im/status-app/pull/23421)
- [Fix Windows nightly E2E: quit shortcut, testnet toggle, WSL fleet](https://github.com/status-im/status-app/pull/23472)
- [chore(@e2e): skip keycard test on macOS temporarily](https://github.com/status-im/status-app/pull/23458)
- [chore(@e2e): cleanup](https://github.com/status-im/status-app/pull/23587)
- [chore(@e2e): fix nightly failures](https://github.com/status-im/status-app/pull/23584)
- [chore(@e2e): fix race condition in benchmarks test](https://github.com/status-im/status-app/pull/23557)
- [chore(@e2e): bump benchmarks test timeout](https://github.com/status-im/status-app/pull/23552)
- [chore(@e2e): deep links cleanup](https://github.com/status-im/status-app/pull/23733)
- [chore(@e2e): add a skill for writing desktop tests](https://github.com/status-im/status-app/pull/23736)
- [chore(@e2e): fix deep links tests](https://github.com/status-im/status-app/pull/23732)
- [tests(@e2e): fix derivation path selection](https://github.com/status-im/status-app/pull/23716)
- [tests(@e2e): fix nightly logos-delivery flake on community tokens](https://github.com/status-im/status-app/pull/23703)
- [chore(@e2e): extend tests scope in PR](https://github.com/status-im/status-app/pull/23672)
- [test(e2e): enable back swap and bridge tests](https://github.com/status-im/status-app/pull/23656)
- [test(e2e): stabilize saved address list checks after model refresh](https://github.com/status-im/status-app/pull/23810)
- [test(e2e): open the needed community channel instead of waiting on the active chat](https://github.com/status-im/status-app/pull/23806)

### Performance tests for desktop application on Windows

* fully qualified name: `ift-ts:qa:status:2026q4-status-qa-desktop:windows-performance-tests`
* owner: nastya
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Continue creating Windows performance tests for the main Status Desktop user flows.
Maintain useful measurements for comparing releases and detecting performance regressions.

#### Deliverables

- PRs extending Windows performance test coverage.
- Performance measurements and tracked regressions.

### New tests

* fully qualified name: `ift-ts:qa:status:2026q4-status-qa-desktop:new-tests`
* owner: Nastya
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/14

#### Description

Add automated coverage for new Status Desktop features, including those delivered in 2.40 and 2.41.
Choose scenarios as feature scope and the automation backlog are clarified with the Status team, and adjust coverage when features are delayed or changed.

#### Deliverables
- [status-im/status-app#22583](https://github.com/status-im/status-app/pull/22583) fix(communities): hide joined members in invite popup after accept request
- [status-im/status-go#7916](https://github.com/status-im/status-go/pull/7916) fix(wallet): omit relay API key on testnet
- [status-im/status-app#22741](https://github.com/status-im/status-app/pull/22741) tests(@e2e): send NFT on testnet
- [status-im/status-app#22734](https://github.com/status-im/status-app/pull/22734) test(@qml): onchain friends nim and QML coverage
- [status-im/status-app#22702](https://github.com/status-im/status-app/pull/22702) tests(@qml): buy crypto links
- [status-im/status-app#22607](https://github.com/status-im/status-app/pull/22607) tests(@e2e): request payment in chat
- [status-im/status-app#22826](https://github.com/status-im/status-app/pull/22826) tests(@e2e): change language in settings and restart
- [status-im/status-app#22809](https://github.com/status-im/status-app/pull/22809) tests(@e2e): verify mentions appearance for contacts and non-contacts in group chat
- [status-im/status-app#22717](https://github.com/status-im/status-app/pull/22717) tests(@e2e): bridge and swap scenarios
- [status-im/status-app#22904](https://github.com/status-im/status-app/pull/22904) test(e2e): add spell check tests
- [status-im/status-app#22828](https://github.com/status-im/status-app/pull/22828) tests(@e2e): community token actions
- [status-im/status-app#22951](https://github.com/status-im/status-app/pull/22951) tests(@e2e): scan qr code from image
- [status-im/status-app#23031](https://github.com/status-im/status-app/pull/23031) tests: browser tests coverage
- [status-im/status-go#8024](https://github.com/status-im/status-go/pull/8024) test(functional): tests for browser
- [status-im/status-app#23112](https://github.com/status-im/status-app/pull/23112) tests(@e2e): add test to check pin messages panel after chat is left
- [tests(@e2e): cover login, language and the recent messages button](https://github.com/status-im/status-app/pull/23251)
- [tests(@e2e): closing app with shortcut must close the app](https://github.com/status-im/status-app/pull/23200)
- [fix(communities): keep file URI for banner crop JSON paths](https://github.com/status-im/status-app/pull/23114)
- [tests(@e2e): add tests to cover save password feature](https://github.com/status-im/status-app/pull/23126)
- [tests(@e2e): keycard applet 4.0 coverage](https://github.com/status-im/status-app/pull/23123)
- [status-im/status-app#23298](https://github.com/status-im/status-app/pull/23298) test(@qml): display zoom confirmation when restart is unsupported
- [status-im/status-app#22895](https://github.com/status-im/status-app/pull/22895) tests(@e2e): tests for threads
- [test(e2e): fix deep links on Windows and Linux](https://github.com/status-im/status-app/pull/23516)
- [test(e2e): cover desktop open-file handoff in e2e and nim](https://github.com/status-im/status-app/pull/23452)
- [tests: stop hiding auto-login behind test mode](https://github.com/status-im/status-app/pull/23429)
- [tests(@e2e): minimise on close](https://github.com/status-im/status-app/pull/23633)
- [tests(@qml): search content types and browser clear data](https://github.com/status-im/status-app/pull/23603)
- [tests: add test for syncing devices with already existing profile and some regression UI tests](https://github.com/status-im/status-app/pull/23595)
- [tests(@e2e): zero onboarding tests](https://github.com/status-im/status-app/pull/23553)
- [test(ens): cover search, list rows, and ENS UI](https://github.com/status-im/status-app/pull/23714)
- [tests: start thread from payment request](https://github.com/status-im/status-app/pull/23673)
- [tests(@e2e): fix nightly failure and add missing coverage](https://github.com/status-im/status-app/pull/23655)
- [test(e2e): cover expandable StatusChatInput](https://github.com/status-im/status-app/pull/23823)
- [test: cover recent wallet, ENS, and chat fixes](https://github.com/status-im/status-app/pull/23767)
- [test(e2e): recovery phrase pairing fallback](https://github.com/status-im/status-app/pull/23779)

### Performance tests for desktop application on Mac

* fully qualified name: `ift-ts:qa:status:2026q4-status-qa-desktop:mac-performance-tests`
* owner: nastya
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Tentative: confirm with Infra whether a supported environment for macOS performance testing can be provided.
If the infrastructure dependency is resolved and the work is prioritized, add performance tests for the main Status Desktop user flows on macOS.

#### Deliverables

- A documented infrastructure decision and any remaining constraints.
- Performance test PRs and measurements if the work proceeds.

### Performance tests for desktop application on Linux

* fully qualified name: `ift-ts:qa:status:2026q4-status-qa-desktop:linux-performance-tests`
* owner: nastya
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Tentative: confirm whether Linux performance testing remains a Q4 priority and identify the scenarios worth covering.
If prioritized, add performance tests for the main Status Desktop user flows on Linux.

#### Deliverables

- A documented scope and prioritization decision.
- Performance test PRs and measurements if the work proceeds.
