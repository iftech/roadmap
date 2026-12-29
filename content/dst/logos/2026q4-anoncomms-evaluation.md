---
title: Anoncomms Evaluation
tags:
  - "2026q4"
  - "dst"
  - "logos"
draft: false
description: "Test new anoncomms binaries on each new version 
or requested feature
and look for regressions,
learn scaling properties and run scaling studies."
---

`ift-ts:dst:logos:2026q4-anoncomms-evaluation`

## Description
Test Anoncomms protocols on each new version or requested feature
and look for regressions,
learn scaling properties and run scaling studies,
understand the limits of anoncomms projects and its behaviour.
Deliver reports and actionable insights.
Do this monthly, reliably, with documentation of findings.

## Task list

### Mix
> *Note*: This needs more input from project

* fully qualified name: `ift-ts:dst:logos:2026q4-anoncomms-evaluation:mix`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
TBD

#### Deliverables
- Code:
- Reports:


### Mix with Discovery
> *Note*: This needs more input from project

* fully qualified name: `ift-ts:dst:logos:2026q4-anoncomms-evaluation:mix-with-discovery`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
TBD

#### Deliverables
- Code:
- Reports:


### De-MLS
> *Note*: This needs more input from project

* fully qualified name: `ift-ts:dst:logos:2026q4-anoncomms-evaluation:de-mls`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
TBD

#### Deliverables
- Code:
- Reports:


### Delivery with service discovery 
> *Note*: This needs more input from project

* fully qualified name: `ift-ts:dst:logos:2026q4-anoncomms-evaluation:delivery-with-service-discovery`
* owner: TBD
* status: not started
* start-date: 2026/10/01
* end-date: 2026/12/31

#### Description
TBD

#### Deliverables
- Code:
- Reports:


### Discovery vs discv5
> *Note*: This needs more input from project

* fully qualified name: `ift-ts:dst:logos:2026q4-anoncomms-evaluation:discovery-vs-discv5`
* owner: Alberto
* status: done
* start-date: 2026/10/01
* end-date: 2026/12/29

#### Description
Compare service discovery and discv5 in network-wide and node-to-node discovery experiments. Run both protocols against updated versions with longer observation windows, publish comparison results, and investigate remaining mid-run issues.

#### Deliverables
- Code:
    - [feat(waku): add shared infrastructure for discovery experiments](https://github.com/iftech/10ksim/pull/476)
- Reports:
    - [Service discovery vs discv5 report](https://app.notion.com/p/Service-discovery-vs-Discv5-4258f96fb65c80df97dec31b181a5c5e)
    - Updated the service-discovery versus discv5 report with anoncomms feedback and the latest benchmark baseline.
    - Published the [service-discovery versus discv5 comparison](https://forum.research.logos.co/t/comparison-between-logos-service-discovery-and-discv5/744), added connection-origin information and answered comments.
- Other:
    - Implemented an experiment comparing service discovery with discv5.
    - Created an image with custom service-discovery changes for the comparison.
    - Measured both discovery processes: discv5 was faster in the normal scenario; service discovery showed unexpected connection reports and did not work in the scenario intended to favor it.
    - Implemented separate network-wide discovery and node-to-node discovery experiments comparing discv5 with service discovery.
    - Created new measurements and plots for the service-discovery comparison.
    - Improved the second discovery experiment with deployment settling time, updated measurements and plots, and separate detection of intentional and accidental service discoveries.
    - Reran longer service-discovery versus discv5 experiments with updated versions. Both experiments produced clearer comparisons; the first still showed issues between minutes 15 and 30.
    - Repeated the service-discovery versus discv5 experiments over QUIC with 1,500 nodes per scenario and updated the comparison report.
