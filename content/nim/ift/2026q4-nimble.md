---
title: 2026q4 Nimble
tags:
  - "2026q4"
  - "nim"
  - "ift"
draft: false
description: Continue Nimble development and review its integration into Messaging, Storage, and Nimbus CI workflows.
---

`ift-ts:nim:ift:2026q4-nimble`

## Description

Continue improving Nimble as a reliable package and build tool for downstream teams.
Build on the Q3 development track and review how Messaging, Storage, and Nimbus use Nimble in CI, identifying integration gaps and coordinating fixes with each team.

## Task List

### Nimble development

* fully qualified name: `ift-ts:nim:ift:2026q4-nimble:development`
* owner: Juan/Constantine
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Continue Nimble development, stabilization, and issue resolution from Q3.
Prioritize outstanding development goals, dependency resolution and lockfile reliability, package installation, and build behavior needed by downstream projects.
Add regression coverage for fixes and update usage documentation when behavior changes.

#### Deliverables
- [nim-lang/nimble#1879](https://github.com/nim-lang/nimble/pull/1879) Warn when updating nimble from a nimble in a different path
- [nim-lang/nimble#1878](https://github.com/nim-lang/nimble/pull/1878) Resolve the version of a named package instead of reusing its cached…
- [nim-lang/nimble#1880](https://github.com/nim-lang/nimble/pull/1880) Docs: Add a note about when to use lock files.
- [nim-lang/nimble#1884](https://github.com/nim-lang/nimble/pull/1884) Refactor: Split dependency resolution into nimblesolver, nimblesat and nimblepubgrub
- [nim-lang/nimble#1883](https://github.com/nim-lang/nimble/pull/1883) Parse each version once in PubGrub instead of on every comparison
- [nim-lang/nimble#1882](https://github.com/nim-lang/nimble/pull/1882) Add --solver:pubgrub
- [nim-lang/nimble#1899](https://github.com/nim-lang/nimble/pull/1899) Fix cached version discovery hiding newer untagged HEAD versions
- [nim-lang/nimble#1898](https://github.com/nim-lang/nimble/pull/1898) bump 0.26.1
- [nim-lang/nimble#1897](https://github.com/nim-lang/nimble/pull/1897) bump chronos
- [nim-lang/nimble#1896](https://github.com/nim-lang/nimble/pull/1896) Fix shell and option injection in VCS commands
- [nim-lang/nimble#1895](https://github.com/nim-lang/nimble/pull/1895) Fix NimScript dependency paths and bootstrap exception handling
- [nim-lang/nimble#1893](https://github.com/nim-lang/nimble/pull/1893) Bumps the nim used to build nimble
- [nim-lang/nimble#1891](https://github.com/nim-lang/nimble/pull/1891) Read taskRequires in any spelling and only for the root package (fixes #1889)
- [nim-lang/nimble#1890](https://github.com/nim-lang/nimble/pull/1890) Keep lock file pins within one PubGrub solve instead of trying them one by one
- [nim-lang/nimble#1887](https://github.com/nim-lang/nimble/pull/1887) Fix nimlangserver tests
- [nim-lang/nimble#1886](https://github.com/nim-lang/nimble/pull/1886) Prefer the system Nim within one PubGrub solve instead of pinning and re-solving
- [nim-lang/nimble#1916](https://github.com/nim-lang/nimble/pull/1916) CI: install Mercurial on Linux and allow Windows 3 hours
- [nim-lang/nimble#1915](https://github.com/nim-lang/nimble/pull/1915) List binaries' sources in nimble dump's entryPoints (fixes #1911, #1912, #1913)
- [nim-lang/nimble#1914](https://github.com/nim-lang/nimble/pull/1914) Read INI-format .nimble files with the INI reader
- [nim-lang/nimble#1909](https://github.com/nim-lang/nimble/pull/1909) Accept HTTP response headers up to 64 KB (fixes #1903)
- [nim-lang/nimble#1908](https://github.com/nim-lang/nimble/pull/1908) a failed Nim download says why, not that the version doesn't exist (#1903)
- [nim-lang/nimble#1907](https://github.com/nim-lang/nimble/pull/1907) Add Nim community packages to the canary
- [nim-lang/nimble#1906](https://github.com/nim-lang/nimble/pull/1906) Reorders repositories to speed up the CI
- [nim-lang/nimble#1902](https://github.com/nim-lang/nimble/pull/1902) bump 0.26.2
- [nim-lang/nimble#1900](https://github.com/nim-lang/nimble/pull/1900) Add a canary comparing release and nightly nimble on important repos
- [nim-lang/nimble#1928](https://github.com/nim-lang/nimble/pull/1928) Fix binary relinking when reinstalling cached packages (fixes #1926)
- [nim-lang/nimble#1927](https://github.com/nim-lang/nimble/pull/1927) Canary: fix false failures and stop testing packages that can't pass here
- [nim-lang/nimble#1925](https://github.com/nim-lang/nimble/pull/1925) Ask to build an unbuilt develop Nim
- [nim-lang/nimble#1924](https://github.com/nim-lang/nimble/pull/1924) Canary: also build the packages Nim's CI tests
- [nim-lang/nimble#1923](https://github.com/nim-lang/nimble/pull/1923) Make nimble dump use the installed locked Nim and write nothing (fixes #1919, fixes #1920)
- [nim-lang/nimble#1922](https://github.com/nim-lang/nimble/pull/1922) CI: move the latest tag to each nightly build's commit
- [nim-lang/nimble#1921](https://github.com/nim-lang/nimble/pull/1921) Canary: run nimble setup before the tests
- [nim-lang/nimble#1936](https://github.com/nim-lang/nimble/pull/1936) Canary: check out repos with plain git so a broken submodule can't fail it
- [nim-lang/nimble#1935](https://github.com/nim-lang/nimble/pull/1935) Fix nimble dump printing nothing for an unbuilt develop Nim
- [nim-lang/nimble#1934](https://github.com/nim-lang/nimble/pull/1934) Fix SAT taking 25 minutes to fail on a large graph with no solution
- [nim-lang/nimble#1933](https://github.com/nim-lang/nimble/pull/1933) Fix invalid package name errors printing "$1" or the name twice
- [nim-lang/nimble#1931](https://github.com/nim-lang/nimble/pull/1931) Fix "No Nim found" for packages that require nothing
- [nim-lang/nimble#1930](https://github.com/nim-lang/nimble/pull/1930) Fix git:// requirements hanging until the connection times out
- [nim-lang/nimble#1929](https://github.com/nim-lang/nimble/pull/1929) Fix SAT failing when a missing package can be avoided
- [nim-lang/setup-nimble-action#20](https://github.com/nim-lang/setup-nimble-action/pull/20) Add nimble-sha256 to pin the release archive's hash (fixes #18)
- [nim-lang/setup-nimble-action#19](https://github.com/nim-lang/setup-nimble-action/pull/19) Retry nimble downloads and resolve only published releases
- [PubGrub as default solver](https://github.com/nim-lang/nimble/pull/1941)
- [PubGrub lazy fetches](https://github.com/nim-lang/nimble/pull/1940)
- [Fix discovery losing a package that shares its repository with another](https://github.com/nim-lang/nimble/pull/1938)
- [nim-lang/nimble#1949](https://github.com/nim-lang/nimble/pull/1949) Re-download a cached package that came from a different URL
- [nim-lang/nimble#1948](https://github.com/nim-lang/nimble/pull/1948) Read namedBin in nimble dump however it is written (fixes #1946)
- [nim-lang/nimble#1947](https://github.com/nim-lang/nimble/pull/1947) Read a package's checkout like its tags during version discovery
- [nim-lang/nimble#1945](https://github.com/nim-lang/nimble/pull/1945) Bump 0.28.0
- [nim-lang/nimble#1944](https://github.com/nim-lang/nimble/pull/1944) Fix develop Nim builds leaving 1.9 GB of csources next to the Nim
- [Skip the SAT retry after an unsat proof and restore -d: instrument builds](https://github.com/nim-lang/nimble/pull/1959)
- [Remove the unused temporary-download fallback](https://github.com/nim-lang/nimble/pull/1958)
- [Remove the unused temporary-download fallback](https://github.com/nim-lang/nimble/pull/1956)
- [Remove the unused legacy install code](https://github.com/nim-lang/nimble/pull/1955)
- [Keep the NimScript cache in the nimble dir](https://github.com/nim-lang/nimble/pull/1954)
- [Make nimble build and nimble run debug builds again, as documented](https://github.com/nim-lang/nimble/pull/1953)
- [Report a loop of package aliases instead of following it](https://github.com/nim-lang/nimble/pull/1952)
- [Reject a second & in a version range before parsing the rest](https://github.com/nim-lang/nimble/pull/1951)
- [Bump 0.28.1](https://github.com/nim-lang/nimble/pull/1968)
- [Fetch the tags of a new clone before trusting the version cache. Fixes #1964](https://github.com/nim-lang/nimble/pull/1966)
- [Warn when a locked package doesn't match the lock file's checksum](https://github.com/nim-lang/nimble/pull/1965)
- [Isolate package-list test fixtures from the public registry](https://github.com/nim-lang/nimble/pull/1963)
- [Warn when a package comes from another repository than its package li…](https://github.com/nim-lang/nimble/pull/1962)
- [Check downloaded Nim archives against their published checksums](https://github.com/nim-lang/nimble/pull/1961)
- Released Nimble 0.28.1.
- [Build every macOS binary in one binaries job](https://github.com/nim-lang/nimble/pull/1974)
- [Extract llvm-mingw without unzip in the binaries workflow](https://github.com/nim-lang/nimble/pull/1973)
- [Solve the requirements of an installed package's active features](https://github.com/nim-lang/nimble/pull/1972)
- [Refresh a stale package list when a dependency isn't in it](https://github.com/nim-lang/nimble/pull/1971)
- [Adds boringssl](https://github.com/nim-lang/packages/pull/3672)
- [Add a published package at a random place in packages.json](https://github.com/nim-lang/nimble/pull/1977)
- [Start git and hg directly on Windows](https://github.com/nim-lang/nimble/pull/1976)
- [Stop when a listed package's repository has another package](https://github.com/nim-lang/nimble/pull/1975)

### CI integration review

* fully qualified name: `ift-ts:nim:ift:2026q4-nimble:ci-integration-review`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description

Review Nimble integration into the CI workflows of Logos Messaging, Logos Storage, and Nimbus.
For each project, inspect the current integration, dependency and lockfile handling, toolchain selection, caching, and build/test execution on its supported CI platforms.
Identify gaps or failures, agree follow-up work with the project owners, and contribute Nimble or workflow fixes where needed.

#### Deliverables

- A review for each of Messaging, Storage, and Nimbus documenting current integration, findings, and recommended changes.
- Issues or PRs addressing integration gaps, with ownership for remaining follow-ups.
- CI validation results for changes made during the review.
