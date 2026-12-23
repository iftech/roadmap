---
title: Logos Storage Evaluation
tags:
  - "2027q1"
  - "dst"
  - "logos"
draft: false
description: Check Logos Storage releases for regressions in file transfer reliability and performance.
---

`ift-ts:dst:logos:2027q1-storage-evaluation`

## Description

We will use the existing [Storage experiment](https://github.com/iftech/10ksim/pull/454) to compare release candidates with the previous release.

## Task List

### Regression testing (recurring)

* fully qualified name: `ift-ts:dst:logos:2027q1-storage-evaluation:regression-testing`
* owner: Alberto
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Run upload and retrieval tests on both versions with the same files and client counts.
Verify file contents, compare transfer times and repeat any runs that show unexpected failures or slowdowns.

#### Deliverables

- A regression report for each tested candidate with success rates, integrity checks, throughput and transfer times.
- Reproduction steps for confirmed regressions and results from retesting fixes.
