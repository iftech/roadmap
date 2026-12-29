---
title: Source Code Level QA
tags:
  - "2026q4"
  - "qa"
  - "logos"
draft: false
description: Prototype an AI code analysis system for bug discovery, independent review, precise classification, and reproducible findings.
---

`ift-ts:qa:logos:2026q4-source-code-level-qa`

## Description

Build an AI code analysis system prototype that helps discover new bugs quickly and turns findings into actionable issues.
Use a second agent to independently review candidate findings and reduce false positives, then provide precise classifications and fix proposals.
Generate proofs or exploit reproductions for high-severity issues and regression tests where possible.

## Task List

### System prototype

* fully qualified name: `ift-ts:qa:logos:2026q4-source-code-level-qa:system-prototype`
* owner: Roman
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/14

#### Description

Prototype an AI code analysis workflow covering:
- Fast discovery of new bugs through agent-assisted code analysis.
- Independent cross-review by a second agent to challenge findings and reduce false positives.
- Precise issue classification, including impact, severity, affected scope, supporting code evidence, and a proposed fix. Use [LEZ issue #866](https://github.com/logos-blockchain/logos-execution-zone/issues/866) as an example of the expected reporting detail.
- Proof or exploit generation to reproduce and demonstrate high-severity findings.
- Regression test creation where possible, so confirmed bugs can be detected automatically in future changes.

#### Deliverables

- A working prototype and documentation for the discovery, cross-review, and reporting workflow.
- Classified findings with supporting evidence, second-agent review results, and fix proposals.
- Reproducible proofs or exploits for high-severity findings, with any reproduction limitations recorded.
- Regression test PRs where feasible, with remaining test coverage gaps documented.
- Ran two rounds of security and specification-compliance scanning on [LEZ Atomic Swaps](https://github.com/gateway-fm/lez-atomic-swaps), using manual prompts and the Bork prototype with structured input.
- Added configurable Claude/Codex model support to Bork.
- Sent Gateway the [LEZ Atomic Swaps v0.2.4 RFP compliance and test-coverage report](https://zealous-polka-dc7.notion.site/v0-2-4-3e58f96fb65c805d8c96d63df98f8a7a).
- Added Bork workflows `audit-spec-test-case-coverage` and `audit-milestone-test-case-coverage`.
- Sent Gateway the [LEZ Atomic Swaps v0.2.5 RFP compliance and test-coverage report](https://zealous-polka-dc7.notion.site/v0-2-5-3ed8f96fb65c804086d9ebaaacae48bc).
- Clarified and fixed CODE-5 for [LEZ Atomic Swaps v0.2.5](https://discord.com/channels/973324189794697286/1526145461025505360/1557941455362719854).
- [iftech/bork#1](https://github.com/iftech/bork/pull/1) feat: workflow files, composed audits, and the findings history
- Added third-party application support, including Notion, to the source-code QA prototype.
- Completed all 53 parts of the [Logos Blockchain v0.3.0 specification audit](https://app.notion.com/p/v0-3-0-3fb8f96fb65c81b29b0af74f0c8a3de0), reporting 12 high, 94 medium, and 67 low findings.
- [iftech/bork#2](https://github.com/iftech/bork/pull/2) feat: cron jobs, the tick, and the triggers that keep a PR green
- [iftech/bork#3](https://github.com/iftech/bork/pull/3) feat: bork top, a full-screen view over one shared snapshot
- [iftech/bork#4](https://github.com/iftech/bork/pull/4) fix: source as a bundle, claimed briefs and collects, delivery by stage
- [iftech/bork#5](https://github.com/iftech/bork/pull/5) feat: per-session model and an effort knob
- [logos-blockchain/logos-blockchain#3911](https://github.com/logos-blockchain/logos-blockchain/issues/3911) Validation rule "ZkSignature by `public_key` over `mantle_txhash`" is never checked. (F-dd99b3f2)
- Added concurrent Bork input consoles and jobs; tested two consoles and two jobs, limited by available hardware.
- [logos-blockchain/logos-execution-zone#1027](https://github.com/logos-blockchain/logos-execution-zone/issues/1027) Store-drained deposit skips the restricted-account guard and halts block production (F-b8196b2e)
- [logos-blockchain/logos-execution-zone#1028](https://github.com/logos-blockchain/logos-execution-zone/issues/1028) A deposit naming a clock or fee account wedges block production zone-wide (F-2f1373ff)
- [logos-blockchain/logos-execution-zone#1029](https://github.com/logos-blockchain/logos-execution-zone/issues/1029) A staked small-order key panics the channel-config update on every sequencer (F-af620781)
- [logos-blockchain/logos-execution-zone#1030](https://github.com/logos-blockchain/logos-execution-zone/issues/1030) getTransactionsByAccount: unchecked offset+limit panics and over-allocates (F-3f6d2668)
- [logos-blockchain/logos-execution-zone#1031](https://github.com/logos-blockchain/logos-execution-zone/issues/1031) Indexer retry gate reset on parking lets a duplicate block hold the slot forever (F-4ccadfb6)
- [logos-blockchain/logos-execution-zone#1032](https://github.com/logos-blockchain/logos-execution-zone/issues/1032) Followers accept forged-shape bridge Deposits with no L1 check (F-b96deac2)
- [logos-blockchain/logos-execution-zone#1033](https://github.com/logos-blockchain/logos-execution-zone/issues/1033) No discriminant between ProgramHeader and ProgramSegment lets WriteSegment forge a header (F-582d225e)
- Ran a Devin security scan of logos-execution-zone and sent the findings for review.
- Ran Devin security scans on status-app and status-go and reported findings privately as security advisories.
- Moved per-session model and effort selection to the brief.
- Implemented two-round finding triage, with human decisions for disagreements between advisor and console agent.
- Added idle-volume build-cache cleanup through `bork clean --cache`.
- Scheduled briefs rejected at capacity for a later cron tick.
- Made Ship select the worker-image variant from the brief.
- Added per-task prompt-cache hit share to Top.
- Completed all 35 parts of the [Logos Execution Zone specification audit](https://app.notion.com/p/v0-3-1-40c8f96fb65c801baaeee0f9ebaecb9a), reporting 7 high, 22 medium, and 41 low findings.
- [logos-blockchain/logos-blockchain#4002](https://github.com/logos-blockchain/logos-blockchain/issues/4002) Phase-2 trusted setup ships a single-contributor zkey, not the spec's multi-party ceremony (F-4a21d458)
- [logos-blockchain/logos-blockchain#4003](https://github.com/logos-blockchain/logos-blockchain/issues/4003) Embedded key bytes carry no hash pin; prebuilt download skips checksum, loader never verifies (F-64a4af2e)
- [logos-blockchain/logos-blockchain#4004](https://github.com/logos-blockchain/logos-blockchain/issues/4004) NAT state machine ignores AutoNAT failures for the observed address, so Phase 2 never starts (F-0b40fed1)
- [logos-blockchain/logos-blockchain#4005](https://github.com/logos-blockchain/logos-blockchain/issues/4005) Confirmed external addresses are never re-tested by AutoNAT; reachability loss goes unnoticed (F-4956cbad)
- [logos-blockchain/logos-blockchain#4006](https://github.com/logos-blockchain/logos-blockchain/issues/4006) Active mapping's renewal timer is recreated on every poll, so port mappings are never renewed (F-1177e1c4)
- [logos-blockchain/logos-blockchain#4007](https://github.com/logos-blockchain/logos-blockchain/issues/4007) PCP mapping result drops /quic-v1, so a successful PCP mapping can never be confirmed or used (F-59084eea)
- [logos-blockchain/logos-blockchain#4008](https://github.com/logos-blockchain/logos-blockchain/issues/4008) PoQ public inputs carry no epoch slot range, so a leader proof for any winning slot verifies (F-a1c4d529)
- [logos-blockchain/logos-blockchain#4009](https://github.com/logos-blockchain/logos-blockchain/issues/4009) No rewards reserve B_t: per-block release is minted with no B_0 = 10^9 cap and never stops (F-8cf312ad)
- [logos-blockchain/logos-blockchain#4010](https://github.com/logos-blockchain/logos-blockchain/issues/4010) Core behaviour verifies each message only against its connection's epoch, blacklisting TP senders (F-9daefab8)
- [logos-blockchain/logos-blockchain#4011](https://github.com/logos-blockchain/logos-blockchain/issues/4011) FailureDetector stamps a release with its last-polled round, so a stalled loop cuts T_M short (F-b4812272)
- Added `bork triage advise --all` to run the advisor across all audits in parallel.
- Linked a `bork/proof/<handle>` proof branch from each filed finding.
- Added optional incremental specification and security audits that reuse previous proofs and coverage.
- [iftech/bork#6](https://github.com/iftech/bork/pull/6) feat(tui): guidance dashboard in bork window
- [iftech/bork#7](https://github.com/iftech/bork/pull/7) feat(install): the install is a copy under ~/.bork, apart from the source checkout
- [iftech/bork#8](https://github.com/iftech/bork/pull/8) feat(window): home lists the repositories, each with its next step
- [iftech/bork#9](https://github.com/iftech/bork/pull/9) feat(window): one console per repository behind the dashboard
- [iftech/bork#10](https://github.com/iftech/bork/pull/10) feat(window): a repository opens into its tasks, findings and evidence
- [iftech/bork#11](https://github.com/iftech/bork/pull/11) feat(window): what a finding rests on, console activity, clearer keys
- [iftech/bork#12](https://github.com/iftech/bork/pull/12) docs: bring the documentation in line with the code
- [feat(cron): fix a finding on request, by a label on its issue](https://github.com/iftech/bork/pull/13)
- [feat(debug): a session to run commands on a repo's tree](https://github.com/iftech/bork/pull/14)
- [feat(debug): sessions in parallel on layers, with fork and cache purge](https://github.com/iftech/bork/pull/15)
- [feat(console): debug sessions as console tools](https://github.com/iftech/bork/pull/16)
- [feat(debug): a session on what a failed task left](https://github.com/iftech/bork/pull/17)
- [feat(debug): a session ends in a gate, a promoted cache or a brief's patch](https://github.com/iftech/bork/pull/18)
- [feat(debug): sessions in bork top, kept work in its disk line, archive](https://github.com/iftech/bork/pull/19)
- [feat(brief): a session's vendor, and a vendor/model check at ship](https://github.com/iftech/bork/pull/20)
- [feat(backup): bork backup and restore, the whole home as a tgz](https://github.com/iftech/bork/pull/21)
- [XPR ads are signed in envelope domain libp2p-peer-record, not libp2p-routing-state (F-f765f301)](https://github.com/iftech/nim-libp2p/issues/3479)
- [XPR ads use envelope payload type 0x0301, not /libp2p/extensible-peer-record/ (F-fe66cfe4)](https://github.com/iftech/nim-libp2p/issues/3480)
- [4096-byte reply read limit rejects GET_ADS responses carrying F_return valid ads (F-6e44602b)](https://github.com/iftech/nim-libp2p/issues/3481)
- [REGISTER and GET_ADS are encoded and dispatched as RPC types 16 and 17, not 6 and 7 (F-7f680511)](https://github.com/iftech/nim-libp2p/issues/3482)
- [lookup counts advertisements, not unique advertisers, toward F_lookup (F-61f16619)](https://github.com/iftech/nim-libp2p/issues/3483)
- [GET_ADS query that times out is cancelled with no retry and no backoff recorded (F-15dfc6ac)](https://github.com/iftech/nim-libp2p/issues/3484)
- [dispatchGetAds accepts a response whose type is missing or not GET_ADS (F-38a27514)](https://github.com/iftech/nim-libp2p/issues/3485)
- [waitingTime rounds w to whole seconds, so E*G becomes 0 and a first REGISTER is admitted ticketless (F-27daf164)](https://github.com/iftech/nim-libp2p/issues/3486)
- [Occupancy score is fixed at 100 when c >= C, so a full cache waits less than at C-1 and evicts (F-1b5e0f51)](https://github.com/iftech/nim-libp2p/issues/3487)
- [Lower-bound state stores the ticket's t_wait_for (capped at E), not the calculated waiting time (F-d8e97335)](https://github.com/iftech/nim-libp2p/issues/3488)
- [registration() returns an empty Message when the key is absent: no REJECTED, no stream close (F-c114aaff)](https://github.com/iftech/nim-libp2p/issues/3489)
- [waitingTime silently caps the occupancy exponent at 10, ignoring a larger configured P_occ (F-b157a1c2)](https://github.com/iftech/nim-libp2p/issues/3490)
- [updateLowerBounds writes the one final wait into the service bound and every IP bound alike (F-ca79c05f)](https://github.com/iftech/nim-libp2p/issues/3491)
- [AdvertisementCache.put inserts every element of ips, so one entry can count the same IP twice (F-96a3d84a)](https://github.com/iftech/nim-libp2p/issues/3492)
- [getAdvertisements builds replies larger than the 4096-byte read limit of the protocol's own peers (F-bad12a3d)](https://github.com/iftech/nim-libp2p/issues/3493)
- [advertiserIps scores the sender's self-announced peerstore addresses when no observed IP exists (F-33157b82)](https://github.com/iftech/nim-libp2p/issues/3494)
- [maintainRegistrations re-selects a registrar that replied Rejected and re-sends the same advert (F-e89a894e)](https://github.com/iftech/nim-libp2p/issues/3495)
- [maintainRegistrations drops a Confirmed registration whose registrar left the bucket and refills it (F-467e83c0)](https://github.com/iftech/nim-libp2p/issues/3496)
- [cbRecords turns lookup results into decoded record objects, not encoded Advertisement bytes (F-f4edee23)](https://github.com/logos-co/logos-libp2p-module/issues/129)
- [discoStartAdvertising and discoLookup require a serviceData argument the spec signatures lack (F-458b0005)](https://github.com/logos-co/logos-libp2p-module/issues/130)
- [iftech/bork#23](https://github.com/iftech/bork/pull/23) feat(spec): record a spec's source and check it at ship, filing and triage
- [iftech/bork#24](https://github.com/iftech/bork/pull/24) feat(image): a base image and variants built on top of it
- [iftech/bork#26](https://github.com/iftech/bork/pull/26) feat(audit): label refused verifiers and overloaded turns, check PRs before filing
- [nim-libp2p service-discovery protocol QA report](https://app.notion.com/p/nim-libp2p-2-5-0-logos-libp2p-module-2-0-0-4278f96fb65c81e8b5a7f48b87e74d11)
- [Zerokit QA report](https://app.notion.com/p/master-3ede28e6d-rln-3-1-0-4278f96fb65c81d1b183ceb5f0aaf4bc)
- [vacp2p/zerokit#447](https://github.com/vacp2p/zerokit/issues/447) verify() returns Err(Synthesis), not Ok(false), for proof values of the wrong mode or slot count (F-d058ac14)
- [vacp2p/zerokit#448](https://github.com/vacp2p/zerokit/issues/448) No upper bound on user_message_limit: out-of-range witness builds and proves but never verifies (F-69400794)
- [vacp2p/zerokit#449](https://github.com/vacp2p/zerokit/issues/449) Non-bit identity_path_index entries pass build() and generate_proof() and yield an invalid proof (F-8e9d9348)
- [vacp2p/zerokit#450](https://github.com/vacp2p/zerokit/issues/450) Proof generation holds the identity secret in a plain Vec&lt;Fr&gt; assignment and frees it unwiped (F-f3507fc6)
- [vacp2p/zerokit#451](https://github.com/vacp2p/zerokit/issues/451) Signal x = 0 is accepted end to end, so the public proof value y equals the identity secret (F-dd469a54)
- [vacp2p/zerokit#452](https://github.com/vacp2p/zerokit/issues/452) OptimalMerkleTree::update_hashes skips odd-aligned ancestors, so set_range leaves a stale root (F-21b0a598)
- [vacp2p/zerokit#453](https://github.com/vacp2p/zerokit/issues/453) init_tree_with_leaves swaps a persistent PmTree for T::default(), a new temporary sled database (F-d2ac3998)
- [vacp2p/zerokit#454](https://github.com/vacp2p/zerokit/issues/454) set_leaves_from with no leaves moves next_index on OptimalMerkleTree, not on Full or PmTree (F-ccf40960)
- [vacp2p/zerokit#455](https://github.com/vacp2p/zerokit/issues/455) get_empty_leaves_indices reads a written-bitmap, not leaf values; PmTree answer flips on reopen (F-e10c4c1f)
- [vacp2p/zerokit#456](https://github.com/vacp2p/zerokit/issues/456) rln::prelude omits FullMerkleTree, OptimalMerkleTree, the tree/hasher traits and error types (F-d62c7f4d)
- [vacp2p/zerokit#457](https://github.com/vacp2p/zerokit/issues/457) OptimalMerkleTree::proof underflows its level counter on a depth-0 tree and panics (F-8a9cfe65)
- [vacp2p/zerokit#458](https://github.com/vacp2p/zerokit/issues/458) FFI slashing functions return the recovered secret as opaque FFI_SecretFr, not a plain FFI_Fr (F-d5a673a0)
- [vacp2p/zerokit#459](https://github.com/vacp2p/zerokit/issues/459) generateProof traps on a zkey/graph pair from different circuits instead of returning an error (F-17e8e7d1)
- [iftech/qa-audits#48](https://github.com/iftech/qa-audits/issues/48) \[REPORT\] \[RFP-004\] Privacy-Preserving Decentralized Exchange (DEX): QA audit report (lez-programs@1cfaa5e)
- [feat(memory): per-repository memory limits, admission by memory, start gap](https://github.com/iftech/bork/pull/25)
- [feat(audit): reader budgets for a finding's text](https://github.com/iftech/bork/pull/27)
- [feat(audit): audit-guide, a guide's steps run on a target over ssh](https://github.com/iftech/bork/pull/28)
- [\[REPORT\] Run a Logos node guide / Logos Docs: QA audit report (logos-docs@5c51724)](https://github.com/iftech/qa-audits/issues/153)
- [feat(console): the steps of each workflow in a popup, named by key and command](https://github.com/iftech/bork/pull/32)
- [fix(console): the friction a newcomer met on home, in the intake and at the ship question](https://github.com/iftech/bork/pull/31)
- [test(journeys): goals walked on the dashboard, by script and by an agent](https://github.com/iftech/bork/pull/30)
- [feat(guidance): the steps of a workflow, shown before it starts and under a task](https://github.com/iftech/bork/pull/29)
- [fix(console): a session the vendor deleted starts a new conversation](https://github.com/iftech/bork/pull/33)
- [feat(audit): brief check suggests the audit mode](https://github.com/iftech/bork/pull/34)
- [fix(issues): a finding bork already filed is not filed a second time](https://github.com/iftech/bork/pull/35)
- [fix(audit): evidence bound to its run, and a filer that keeps to its repository](https://github.com/iftech/bork/pull/36)
- [\[REPORT\] Run a Logos node guide / Logos Docs: QA audit re-run report (logos-docs@12cd571)](https://github.com/iftech/qa-audits/issues/154)
- [Step 6.3's first downloadToUrl on a just-started Storage node times out at 20 s; no retry given (F-2a5b1dae)](https://github.com/logos-co/logos-docs/issues/906)
- [The systemd bootstrap script prints done and exits 0 even when Storage or Delivery never starts (F-3eae90bf)](https://github.com/logos-co/logos-docs/issues/907)
- Reran the Logos node v0.4 audit guide: all nine issues from the previous audit were fixed; two new issues were filed.
