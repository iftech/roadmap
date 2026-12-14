---
title: 2027q1 Nim Core Libraries
tags:
  - "2027q1"
  - "nim"
  - "ift"
draft: false
description: Maintain Nim core libraries and tooling, expand IDE support, and add a BoringSSL TLS backend to Chronos.
---

`ift-ts:nim:ift:2027q1-nim-core-libs`

## Description

Maintain Nim core libraries and tooling, expand IDE support, and add a BoringSSL TLS backend to Chronos.

## Task List

### Documentation improvement

* fully qualified name: `ift-ts:nim:ift:2027q1-nim-core-libs:docs-improvement`
* owner: Constantine
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Improve core-library API documentation, runnable examples, integration guidance, and documentation tooling for downstream teams.

#### Deliverables

- Documentation and tooling PRs.
- Validated examples and documentation builds.

### Maintenance

* fully qualified name: `ift-ts:nim:ift:2027q1-nim-core-libs:maintenance`
* owner: Constantine
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Maintain Nim core libraries, resolve defects and toolchain compatibility issues, and support downstream builds, tests, and CI.

#### Deliverables

- Library and compatibility fixes with regression tests.
- Tracked downstream issues and build or CI verification results.

### Nimlangserver maintenance and improvements

* fully qualified name: `ift-ts:nim:ift:2027q1-nim-core-libs:nimlangserver`
* owner: Juan/Esteban/Constantine
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Maintain and improve nimlangserver and nimsuggest reliability, protocol handling, performance, and regression coverage.

#### Deliverables

- Tooling fixes and improvements with regression tests.
- Release or usage documentation and validation against representative projects.

### Nimlangserver and nimsuggest support for IFT projects

* fully qualified name: `ift-ts:nim:ift:2027q1-nim-core-libs:ift-project-ide-support`
* owner: TBD
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Improve nimlangserver and nimsuggest support one IFT project at a time, reproducing tooling problems and validating fixes against real development workflows.

#### Deliverables

- Project-specific tooling fixes and regression tests.
- A record of supported projects, validation results, and remaining follow-ups.

### Nim 2.4.x upgrades for IFT projects

* fully qualified name: `ift-ts:nim:ift:2027q1-nim-core-libs:nim-2-4-upgrades`
* owner: Esteban
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Continue upgrading major IFT projects to Nim 2.4.x, resolve compatibility issues, and validate supported builds, tests, and applicable incremental-compilation improvements.

#### Deliverables

- PRs upgrading remaining projects and their CI toolchains to Nim 2.4.x.
- Compatibility fixes and build and test results for supported platforms.
- Validation and adoption notes for available incremental-compilation improvements.

### Nim Lint maintenance and new features

* fully qualified name: `ift-ts:nim:ift:2027q1-nim-core-libs:nim-lint`
* owner: Constantine
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Maintain Nim Lint, extend prioritized rules and analysis capabilities, and improve CI integration for downstream projects.

#### Deliverables

- Linter fixes, new rules or analysis features, and regression tests.
- Updated rule documentation, CI integrations, and release notes.

### Chronos BoringSSL TLS backend

* fully qualified name: `ift-ts:nim:ift:2027q1-nim-core-libs:chronos-boringssl`
* owner: nitely
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Add a BoringSSL-backed Chronos TLS stream with TLS 1.2 and 1.3 support and a staged transition from BearSSL.

#### Deliverables

- PRs implementing the BoringSSL TLS stream and compile-time backend selection alongside BearSSL for a transition release.
- Tests for TLS 1.2 and TLS 1.3 handshakes, graceful shutdown, half-close behavior where supported, and connection-close coordination.
- Downstream validation of the Nimbus checkpoint-sync regression, including compatibility with the endpoint's required key-exchange group.
- Build and dependency configuration, migration guidance, and criteria for retiring BearSSL after the transition release.

References: [Chronos BoringSSL backend](https://github.com/status-im/nim-chronos/issues/696), [Nimbus checkpoint-sync compatibility](https://github.com/status-im/nimbus-eth2/issues/9613).
