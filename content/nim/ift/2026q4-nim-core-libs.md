---
title: 2026q4 Nim Core Libraries
tags:
  - "2026q4"
  - "nim"
  - "ift"
draft: false
description: Maintain Nim core libraries, integrate NimTortoise improvements, expand IDE support for IFT projects, and upgrade major projects to Nim 2.4.x.
---

`ift-ts:nim:ift:2026q4-nim-core-libs`

## Description

Maintain and document the foundational Nim libraries used by IFT teams.
Improve nimlangserver by integrating useful NimTortoise changes into mainstream nimlangserver and following the separation of protocol handling, JSON serialization, and protocol data models used by nim-web3.
Extend nimlangserver and nimsuggest support to more IFT projects, tackling one project at a time, and upgrade major IFT projects to Nim 2.4.x.

## Task List

### Documentation Improvement

* fully qualified name: `ift-ts:nim:ift:2026q4-nim-core-libs:docs-improvement`
* owner: Constantine
* status: in progress (10%)
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Continue improving documentation for Nim core libraries, including missing API guidance, runnable examples, and integration notes needed by downstream teams.
Improve documentation tooling where it helps keep package documentation accurate and maintainable.

#### Deliverables

- Documentation PRs covering identified gaps and downstream usage examples.
- Documentation tooling improvements and validation of the updated examples or builds.

### Maintenance

* fully qualified name: `ift-ts:nim:ift:2026q4-nim-core-libs:maintenance`
* owner: Constantine/Esteban
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Provide ongoing maintenance and fixes across Nim core libraries.
Triage issues, address regressions and compatibility problems, support downstream consumers, and maintain tests and CI as dependencies and toolchains evolve.

#### Deliverables

- PRs fixing library defects and maintaining compatibility, tests, and CI.
- Tracked issues and verification results for downstream integration problems.
- [nim-lang/Nim#26281](https://github.com/nim-lang/Nim/pull/26281) Feature: Control Nimsuggest's memory consumption cap with runtime flag
- [status-im/nim-stew#291](https://github.com/status-im/nim-stew/pull/291) `recordFields`: fix false `--styleCheck` error for a field named like its type
- [status-im/nim-stew#279](https://github.com/status-im/nim-stew/pull/279) `toHex`: faster vectorized version
- [status-im/nim-stew#281](https://github.com/status-im/nim-stew/pull/281) Fix #85; Add `validateUtf8` to `utfutils`
- [nim-lang/Nim#26443](https://github.com/nim-lang/Nim/pull/26443) Add a line about `nim book` to the `--fullhelp`.
- [nim-lang/langserver#489](https://github.com/nim-lang/langserver/pull/489) CI: Start MCP publish after GitHub Release.
- [status-im/nim-taskpools#75](https://github.com/status-im/nim-taskpools/pull/75) Fix #67; "Allow GC type task result" regression
- [status-im/nim-taskpools#76](https://github.com/status-im/nim-taskpools/pull/76) CI speed up
- [status-im/nim-taskpools#77](https://github.com/status-im/nim-taskpools/pull/77) Workaround data race in `example` thread join
- [status-im/nimbus-common-workflow#37](https://github.com/status-im/nimbus-common-workflow/pull/37) Add `nim/doc` & `nim/tools` to cache
- [status-im/nim-chronos#730](https://github.com/status-im/nim-chronos/pull/730) Fix doc examples.
- [status-im/nim-chronos#742](https://github.com/status-im/nim-chronos/pull/742) Add missing `asyncengine` nimdoc symbols
- [docker-library/official-images#22631](https://github.com/docker-library/official-images/pull/22631) Add Nim 2.4.0 and 2.2.14.
- [status-im/nimbus-common-workflow#46](https://github.com/status-im/nimbus-common-workflow/issues/46) Common workflow doesn't work for packages that use the Nim compiler API
- [Bump websock to 0.5.x](https://github.com/status-im/nim-json-rpc/pull/312)
- [Bump chronos to 4.6.x](https://github.com/status-im/nim-websock/pull/204)
- [Fix flaky autobahn tests](https://github.com/status-im/nim-websock/pull/205)
- [`isRelativeTo`: fix for paths on different drive or network on Windows](https://github.com/nim-lang/Nim/pull/26571)
- [nimsuggest: don't recompile a module on every query when its buffer is unchanged](https://github.com/nim-lang/Nim/pull/26446)
- [Add Nim 2.4.2 and Nim 2.4.4.](https://github.com/docker-library/official-images/pull/23033)
- [Bump to v0.10.0](https://github.com/nitely/nim-normalize/pull/19)
- [Ensure `raises: [], gcsafe`](https://github.com/nitely/nim-normalize/pull/18)
- [Auto generate docs](https://github.com/nitely/nim-normalize/pull/17)
- [Validate utf8 in debug mode](https://github.com/nitely/nim-normalize/pull/16)
- [Remove deprecated APIs](https://github.com/nitely/nim-normalize/pull/15)
- [Fix `isNF`](https://github.com/nitely/nim-normalize/pull/14)

### Nimlangserver improvements

* fully qualified name: `ift-ts:nim:ift:2026q4-nim-core-libs:nimlangserver`
* owner: Juan/Esteban/Constantine
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/01

#### Description

Use AI-assisted analysis to identify the useful improvements and fixes in NimTortoise and merge them into mainstream nimlangserver, adapting changes where needed.
Integration is blocked by Esteban's major nimlangserver rewrite; coordinate with that work before merging the selected changes.
Identify the NimTortoise repository, source commits, and upstream target branch before selecting changes; these references remain to be specified.

Use the nim-web3 approach as the model for the LSP implementation:
- Keep JSON-RPC protocol handling in `nim-json-rpc`.
- Define an LSP-specific `nim-json-ser` flavor for interpreting and emitting protocol JSON, including null values, number formatting, and missing or extra fields.
- Represent the protocol data model with Nim objects that map directly to the [LSP 3.18 specification](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/), starting with the messages and structures used by nimlangserver today.
- Make additional protocol objects straightforward to add using the same model. Generating objects from the specification is optional; the task does not require implementing every LSP feature.
- Add regression tests for imported fixes and serialization tests for the supported protocol objects and edge cases.

#### Deliverables

- An AI-assisted NimTortoise review identifying source commits, target branch, selected fixes, and deferred changes.
- PRs integrating selected NimTortoise fixes and improvements into mainstream nimlangserver after coordination with Esteban's rewrite.
- An LSP JSON serialization flavor and Nim protocol objects for the currently used messages and structures.
- Regression and serialization tests, plus guidance for adding further protocol objects.
- [nim-lang/langserver#484](https://github.com/nim-lang/langserver/pull/484) Run macOS CI on Apple Silicon (macos-latest)
- [nim-lang/langserver#483](https://github.com/nim-lang/langserver/pull/483) bumps setup-nimble-action from v1 to v2
- [nim-lang/langserver#482](https://github.com/nim-lang/langserver/pull/482) Build macOS amd64 binary with an explicit x86_64 target
- [nim-lang/langserver#448](https://github.com/nim-lang/langserver/pull/448) Avoid some dangling nimsuggests
- [status-im/nim-json-rpc#300](https://github.com/status-im/nim-json-rpc/pull/300) Add `lastError` to `RpcConnection`
- [status-im/nim-json-rpc#302](https://github.com/status-im/nim-json-rpc/pull/302) Pipes transport
- [status-im/nim-json-rpc#296](https://github.com/status-im/nim-json-rpc/pull/296) Stdio transport
- [nim-lang/langserver#454](https://github.com/nim-lang/langserver/pull/454) Docs: Explain multi-entry-point project mapping
- [nim-lang/langserver#479](https://github.com/nim-lang/langserver/pull/479) Add nimsuggestMaxMemory config value to complement nimsuggest's new `--maxMemory` option.
- [nim-lang/langserver#488](https://github.com/nim-lang/langserver/pull/488) Bump to v1.16.0
- [nim-lang/langserver#473](https://github.com/nim-lang/langserver/pull/473) Transport v2
- [nim-lang/langserver#486](https://github.com/nim-lang/langserver/pull/486) Cancel nimsuggestInit on shutdown
- [nim-lang/Nim#26438](https://github.com/nim-lang/Nim/pull/26438) nimsuggest: add `outline2`, a parse-only outline
- [nim-lang/Nim#26447](https://github.com/nim-lang/Nim/pull/26447) nimsuggest: save up to 250ms for every query on +v3
- [nim-lang/langserver#491](https://github.com/nim-lang/langserver/pull/491) Disable auto chk file by default
- [nim-lang/langserver#492](https://github.com/nim-lang/langserver/pull/492) Fix progress token
- [nim-lang/langserver#490](https://github.com/nim-lang/langserver/pull/490) Use nimsuggest `outline2` when possible
- [nim-lang/langserver#487](https://github.com/nim-lang/langserver/pull/487) Remove process monitor
- [nim-lang/langserver#496](https://github.com/nim-lang/langserver/pull/496) Check project after external edit
- [nim-lang/langserver#495](https://github.com/nim-lang/langserver/pull/495) Fix restart nimsuggest on configuration changes
- [nim-lang/langserver#494](https://github.com/nim-lang/langserver/pull/494) Await workspace configuration
- [nim-lang/langserver#493](https://github.com/nim-lang/langserver/pull/493) Avoid showing chk file result for an old file edit
- [nim-lang/langserver#513](https://github.com/nim-lang/langserver/pull/513) Stop only closed files Nimsuggests
- [nim-lang/langserver#512](https://github.com/nim-lang/langserver/pull/512) Get Nimsuggest without opening files in tools
- [nim-lang/langserver#511](https://github.com/nim-lang/langserver/pull/511) Remove get Nimsuggest retries
- [nim-lang/langserver#510](https://github.com/nim-lang/langserver/pull/510) Mark a file unsaved only when it differs from the disk
- [nim-lang/langserver#509](https://github.com/nim-lang/langserver/pull/509) Track the last used nimsuggest by project file
- [nim-lang/langserver#508](https://github.com/nim-lang/langserver/pull/508) Avoid project file open on `didOpenFile`
- [nim-lang/langserver#507](https://github.com/nim-lang/langserver/pull/507) Reuse nimsuggest only if file is known
- [nim-lang/langserver#506](https://github.com/nim-lang/langserver/pull/506) Enforce the nimsuggest cap for mapped projects
- [nim-lang/langserver#505](https://github.com/nim-lang/langserver/pull/505) Fix reuse nimsuggest right project
- [nim-lang/langserver#504](https://github.com/nim-lang/langserver/pull/504) Make `shutdownNimsuggest` reentrant
- [nim-lang/langserver#503](https://github.com/nim-lang/langserver/pull/503) Avoid `nimble dump` on shutdown
- [nim-lang/langserver#502](https://github.com/nim-lang/langserver/pull/502) Fix project resolve for dirs outside `srcDir`
- [nim-lang/langserver#501](https://github.com/nim-lang/langserver/pull/501) Fix failed `nimble dump` handling
- [nim-lang/langserver#499](https://github.com/nim-lang/langserver/pull/499) Log nimsuggest stderr immediately
- [nim-lang/langserver#498](https://github.com/nim-lang/langserver/pull/498) Lazy nimble project resolve
- [nim-lang/langserver#525](https://github.com/nim-lang/langserver/pull/525) Stop nimsuggest before starting a new one on restart
- [nim-lang/langserver#524](https://github.com/nim-lang/langserver/pull/524) Remove nimsuggest restart retries
- [nim-lang/langserver#522](https://github.com/nim-lang/langserver/pull/522) Fix crash on bad URI request
- [nim-lang/langserver#521](https://github.com/nim-lang/langserver/pull/521) Use paths internally instead of uris
- [nim-lang/langserver#520](https://github.com/nim-lang/langserver/pull/520) Nimsuggest globalSymbols command clean up
- [nim-lang/langserver#519](https://github.com/nim-lang/langserver/pull/519) Do not publish stale project check diagnostics
- [nim-lang/langserver#518](https://github.com/nim-lang/langserver/pull/518) Use distinct types for URI and Path
- [nim-lang/langserver#517](https://github.com/nim-lang/langserver/pull/517) Remove forward declarations
- [nim-lang/langserver#515](https://github.com/nim-lang/langserver/pull/515) Support multi-root workspaces
- [nim-lang/langserver#516](https://github.com/nim-lang/langserver/pull/516) Resolve package by nimble file + `nimble.paths`
- [nim-lang/langserver#523](https://github.com/nim-lang/langserver/pull/523) Restart nimsuggest on `nimble.paths` changes
- [nim-lang/langserver#526](https://github.com/nim-lang/langserver/pull/526) Fix `cancelTest` race crash
- [nim-lang/langserver#530](https://github.com/nim-lang/langserver/pull/530) Run `nim --version` and `nimsuggest --info` async
- [nim-lang/langserver#528](https://github.com/nim-lang/langserver/pull/528) Stop capped nimsuggests on workspace folder change
- [nim-lang/langserver#529](https://github.com/nim-lang/langserver/pull/529) Do not return a stopping instance in getNimsuggest
- [nim-lang/langserver#527](https://github.com/nim-lang/langserver/pull/527) Avoid notifications in MCP mode
- [nim-lang/langserver#500](https://github.com/nim-lang/langserver/pull/500) Fix MCP `nimFindSymbols` and `nimCheckProject` take a file uri
- [nim-lang/nimony#2955](https://github.com/nim-lang/nimony/pull/2955) nifmake: add `--keepgoing` option
- [nim-lang/Nim#26685](https://github.com/nim-lang/Nim/pull/26685) IC: reuse module symbols of re-exported modules
- [nim-lang/Nim#26686](https://github.com/nim-lang/Nim/pull/26686) IC: don't rerun the config producer after a no-op nim.cfg save
- [Fix #437; Remove all JsonNode conversions](https://github.com/nim-lang/langserver/pull/541)
- [Fix #407; Support string id requests](https://github.com/nim-lang/langserver/pull/540)
- [`.gitignore` files without extension](https://github.com/nim-lang/langserver/pull/539)
- [Show `nimble dump` failed message](https://github.com/nim-lang/langserver/pull/537)
- [Update dependencies](https://github.com/nim-lang/langserver/pull/533)
- [Update binaries workflow `macos-15`](https://github.com/nim-lang/langserver/pull/535)
- [Remove `%*` JsonNode conversions](https://github.com/nim-lang/langserver/pull/534)
- [Bump to v1.18.0](https://github.com/nim-lang/langserver/pull/532)
- [nim-lang/langserver#548](https://github.com/nim-lang/langserver/pull/548) Avoid starting nimsuggest on open file notification
- [nim-lang/langserver#546](https://github.com/nim-lang/langserver/pull/546) Ensure nimsuggest stops when marked failed
- [nim-lang/langserver#544](https://github.com/nim-lang/langserver/pull/544) `protocol/types`: add regression tests
- [nim-lang/langserver#543](https://github.com/nim-lang/langserver/pull/543) Follow LSP spec types
- [nim-lang/langserver#542](https://github.com/nim-lang/langserver/pull/542) `protocol/types`: use plain objects with `extends` instead of ref's
- [status-im/nim-chronos#741](https://github.com/status-im/nim-chronos/pull/741) Fix `POSIX_SPAWN` flags &amp; avoid inheriting `SIG_IGN` in spawned processes
- [nim-lang/Nim#26798](https://github.com/nim-lang/Nim/pull/26798) `getTypeImpl`: copy field and parameter name nodes
- [Refactor `getNimsuggestPathAndVersion`](https://github.com/nim-lang/langserver/pull/549)
- [Small refactor for the progress api](https://github.com/nim-lang/langserver/pull/561)
- [Show nimsuggest creation progress](https://github.com/nim-lang/langserver/pull/560)
- [Remove nimsuggest startup timeout](https://github.com/nim-lang/langserver/pull/559)
- [Add `maxNimsuggestInits` concurrency cap](https://github.com/nim-lang/langserver/pull/553)
- [Add `nim.maxNimsuggestBuildProcesses` concurrency cap](https://github.com/nim-lang/langserver/pull/552)
- [Filter supported file extensions](https://github.com/nim-lang/langserver/pull/558)
- [Run nimble and nims in a new nimsuggest](https://github.com/nim-lang/langserver/pull/557)
- [Multi-project entrypoints support](https://github.com/nim-lang/langserver/pull/551)
- [Stop nimsuggest on exit signals](https://github.com/nim-lang/langserver/pull/555)
- [Bump dependencies](https://github.com/nim-lang/langserver/pull/554)

### Nimlangserver and nimsuggest support for IFT projects

* fully qualified name: `ift-ts:nim:ift:2026q4-nim-core-libs:ift-project-ide-support`
* owner: Esteban
* status: in progress (10%)
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Fix nimlangserver and nimsuggest for more IFT projects.
Build on the successful focus on Constantine and nimbus-eth1: tackle one project at a time, reproduce its tooling problems, and deliver fast, visible improvements before moving to the next project.
Validate fixes against each project's real codebase and workflows.

#### Deliverables

- Issues and PRs fixing nimlangserver and nimsuggest problems in additional IFT projects.
- Regression tests and project-level validation results for the fixes.
- A record of supported projects, resolved problems, and remaining follow-ups.

### Nim 2.4.x upgrades for IFT projects

* fully qualified name: `ift-ts:nim:ift:2026q4-nim-core-libs:nim-2-4-upgrades`
* owner: Esteban
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Upgrade major IFT projects, including Nimbus and nim-libp2p, to Nim 2.4.x.
Coordinate with project owners, resolve compatibility issues, and validate builds and tests on the supported platforms.
Aim to benefit from incremental compilation and other applicable Nimony-related improvements, verifying their availability and practical benefit in the adopted toolchain.

#### Deliverables

- PRs upgrading the selected IFT projects and their CI toolchains to Nim 2.4.x.
- Compatibility fixes and passing build and test results for each upgraded project.
- Validation of available incremental-compilation and related toolchain improvements, with adoption notes for downstream teams.
- [status-im/nimbus-eth2#9483](https://github.com/status-im/nimbus-eth2/pull/9483) Fix `LightClientManager` stop function
- [nim-lang/Nim#26828](https://github.com/nim-lang/Nim/pull/26828) IC: fields of a generic instance from another module lose their line info
- [Fix #26826; IC: `localPassC` not applied to the extra C files of a split module](https://github.com/nim-lang/Nim/pull/26854)
- [Fix missing imports in tests](https://github.com/status-im/nimbus-eth2/pull/9572)
- [fixes #26889; IC refc: `invalid use of incomplete typedef` on a generic ref object](https://github.com/nim-lang/Nim/pull/26919)
- [fixes #26891; IC: `{.exportc, dynlib.}` variable fails to link with 'multiple definition'...](https://github.com/nim-lang/Nim/pull/26903)
- [fixes #26980; IC: `up references do not agree` error when a generic with closures is emitted into several modules](https://github.com/nim-lang/Nim/pull/26981)
- [fixes #26927, #26928, #26933, #26934; IC compiling errors](https://github.com/nim-lang/Nim/pull/26962)
- [fixes #26972, #26973; closure is lost when assigned through a lifted hook on `refc`](https://github.com/nim-lang/Nim/pull/26974)
- [Fix test missing import](https://github.com/status-im/nim-json-rpc/pull/313)
- [Fix conflicting blst types when `blst.h` is included before `blscurve`](https://github.com/status-im/nim-blscurve/pull/201)
- [Fix misc compile errors](https://github.com/status-im/nimbus-eth1/pull/5361)
- [IC: escape `.` in field names](https://github.com/nim-lang/Nim/pull/27064)
- [IC: fix signature type name collisions](https://github.com/nim-lang/Nim/pull/27061)
- [fixes #27004; IC: `expression has no type` for a generic call returning a recursive generic type](https://github.com/nim-lang/Nim/pull/27062)
- [fixes #27006; IC: proc taking a generic `distinct` type runs the instance for a different type argument](https://github.com/nim-lang/Nim/pull/27065)

### Nim lint

* fully qualified name: `ift-ts:nim:ift:2026q4-nim-core-libs:nim-lint`
* owner: Constantine
* status: done
* start-date: 2026/10/01
* end-date: 2026/11/10

#### Description

Develop a Nim static-analysis linter with a unified API for pluggable, configurable rules that enforce coding conventions and best practices beyond `nim check` and formatting.
Provide initial rules for IFT projects, such as flagging `asyncSpawn`, with severity levels and inline ignores; support community rules and CI/PR reporting.

#### Deliverables
- Linter engine, initial rules, and documentation for adding rules and integrating checks into CI.
- Wrote the second nim-lint specification after feedback on the first prototype.
- Implemented a prototype based on the reviewed second nim-lint specification.
- Implemented per-line lint disabling.
- Implemented a GitHub Action for nim-lint.
- [iftech/nim-libp2p#3355](https://github.com/iftech/nim-libp2p/pull/3355) feat: replace audit_logs.py with custom lint linter
- [iftech/nim-libp2p#3367](https://github.com/iftech/nim-libp2p/issues/3367) feat: Linting: Implement `make lint`
- [Nim Lint documentation](https://iftech.github.io/nim-lint/)
- Added local linters to the cache-invalidation key.
- Added exit-code tests.
- Released [Nim Lint 1.0.0](https://forum.nim-lang.org/t/14279)
- [iftech/nim-lint#4](https://github.com/iftech/nim-lint/issues/4) lint ideas
- [iftech/nim-libp2p#3369](https://github.com/iftech/nim-libp2p/issues/3369) feat: Linters: Enforce implicit `result` is not used.
- Designed semantic and raw-source checks for nim-lint.
- [Feature: Semantic checks and raw source checks](https://github.com/iftech/nim-lint/pull/6)
- [feat: Linting: Check that all logged types have `formatIt` implemented or call `shortLog`](https://github.com/iftech/nim-libp2p/issues/3366)
- Released Nim Lint 1.1.0.
- Added linting to Nim Lint itself.
- Released [Nim Lint 1.1.1](https://github.com/iftech/nim-lint/blob/develop/changelog.md#111-november-25-2026).
- [iftech/nim-libp2p#3548](https://github.com/iftech/nim-libp2p/pull/3548) ci(lint): check implicit result usage
- [iftech/nim-libp2p#3474](https://github.com/iftech/nim-libp2p/pull/3474) feat: formatIt and shortLog linter
- [iftech/nim-libp2p#3556](https://github.com/iftech/nim-libp2p/pull/3556) ci(lint): avoid crashing on empty chronicles messages
- [iftech/nim-libp2p#3555](https://github.com/iftech/nim-libp2p/pull/3555) ci(lint): enforce source license headers
- [iftech/nim-libp2p#3554](https://github.com/iftech/nim-libp2p/pull/3554) ci(lint): require issue references in T&#79;DO comments
- [ci(lint): prefer shared PeerId test helpers](https://github.com/iftech/nim-libp2p/pull/3551)
- [ci(lint): flag redundant completed guards around cancel](https://github.com/iftech/nim-libp2p/pull/3550)
- [ci(lint): lint against forbidden patterns](https://github.com/iftech/nim-libp2p/pull/3549)
- [ci(lint): report each implicit result use at its source location](https://github.com/iftech/nim-libp2p/pull/3589)
- Released Nim Lint 1.2.0 with improved targeted runs, source selection and ignored patterns, and the first stock header check.
- Released Nim Lint 1.2.1 with a generic regular-expression pattern check.
- Merged all 12 nim-libp2p lint checks, including two semantic checks.
- [GitHub Action: Use comments instead of annotations](https://github.com/iftech/nim-lint/issues/11)
- [add std output with total time execution summary](https://github.com/iftech/nim-lint/issues/10)
- [configurable lint scope](https://github.com/iftech/nim-lint/issues/19)
- [lint: no global values](https://github.com/iftech/nim-lint/issues/13)
- [ci(lint): Add a check for global vars usage](https://github.com/iftech/nim-libp2p/pull/3673)
- Released Nim Lint [1.3.0, 1.3.1 and 1.3.2](https://iftech.github.io/nim-lint/changelog.html), adding configurable lint strategies and a global-variable check.
- [Checks: Add a TO&#68;O comment check.](https://github.com/iftech/nim-lint/pull/28)
- [feat(action): remove old findings](https://github.com/iftech/nim-lint/pull/33)
- Released Nim Lint 1.3.3 and 1.3.4.
- [Add the implicit result check to the stock checks](https://github.com/iftech/nim-lint/commit/759c81590d8917dee44ed1930c0729241f2b5d27)
- [Feature: Add checks for chronicles](https://github.com/iftech/nim-lint/pull/30)
- [Feature/check silent exceptions](https://github.com/iftech/nim-lint/pull/38)
- [Checks: patterns: Add `includeComments` setting (false by default).](https://github.com/iftech/nim-lint/pull/36)
- [chore: Replace custom linters with stock ones, cover custom linters with tests](https://github.com/iftech/nim-libp2p/pull/3679)
- Released [Nim Lint 1.3.5](https://iftech.github.io/nim-lint/changelog.html#changelog-Z1dot3dot5-december-23-2026).
