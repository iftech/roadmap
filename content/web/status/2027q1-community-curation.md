---
title: Community Curation
tags:
  - "2027q1"
  - "web"
  - "status"
draft: false
description: Make the Community Curation dapp load, vote, and work on phones reliably.
---

`ift-ts:web:status:2027q1-community-curation`

## Description

[curate.status.app](https://curate.status.app/votes) is the dapp where SNT holders vote on which communities appear in the Status Communities directory. Its code is in [`apps/community-dapp`](https://github.com/status-im/status-web/tree/develop/apps/community-dapp) in the `status-web` repository, following the migration in [[web/status/2026q1-community-curation|2026q1-community-curation]].

Status asked for maintenance and fixes in Q1. The Web team audited the live dapp on 2026/12/22:

- The directory took about 155 seconds to show 2 of its 10 communities. The other 8 disappeared without a message.
- The Votes and Featured pages never finished loading.
- Some actions turn the page blank, and phones get a shrunken desktop page.

The tasks below fix these problems on the current stack, so most of the quarter stays available for the [[web/status/2027q1-status-website|Status website revamp]]. The scope and order are a proposal based on the audit, to be confirmed with Volo.

## Task List

### Stability

- fully qualified name: `ift-ts:web:status:2027q1-community-curation:stability`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Stop the crashes and make every vote usable, even when a community's details cannot be loaded. Sorting votes by name and opening a community in the mobile layout both turn the page blank today. Vote cards also wait for details that may never arrive, although the vote itself is stored on chain.

Add monitoring and turn the existing tests back on, so later changes are safer and failures are noticed.

#### Deliverables

- PRs fixing both crashes, with an error page instead of a blank screen.
- Vote and community cards shown from on-chain data, with a "details unavailable" state and a retry.
- Existing unit tests running in CI, with browser tests for the main pages on desktop and mobile.
- Uptime checks, error reporting, and usage analytics for the dapp.

### Voting reliability

- fully qualified name: `ift-ts:web:status:2027q1-community-curation:voting-reliability`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Make sure votes are sent, checked, counted, and finalized correctly, and that voters are told what happened. The dapp can currently report a vote as sent when it was not, and signed votes are lost if nobody records them on chain before the deadline. These fixes are in the dapp and do not need new contracts. They should ship before Status promotes another vote.

#### Deliverables

- PRs fixing how the dapp prepares, checks, and finalizes votes, with tests for each case.
- Clear pending, success, rejected, and failed states, with a link to the transaction.
- Signing tested with Status Wallet and MetaMask.
- A reminder or scheduled job so that votes are recorded and finalized on time.
- Voting rules on the Info page and in the forms that match the contracts.

### Community details loading

- fully qualified name: `ift-ts:web:status:2027q1-community-curation:details-loading`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Show community names, descriptions, and logos within seconds, for every community that has them. The dapp requests communities one after another from the Waku network and shows nothing until all of them have been tried. One community uses a message format that `status-js` cannot read, which also breaks its page on status.app.

Seven of the ten communities have no details left on the network, which keeps messages for 30 days. To keep this from happening to other communities, the dapp needs its own saved copy of the last known details. The seven already missing will have to come from the community owners or from Status.

#### Deliverables

- PR in `status-js` to read that message format, checked on the dapp and on status.app community pages.
- PRs loading communities in parallel and showing each one as soon as it is ready.
- A saved copy of each listed community's last known details, updated on a schedule, so communities stay visible after their messages expire on Waku.
- A list of the communities with missing details, with a source found for each or a removal proposed to Status.
- Loading times before and after, with a target of under 5 seconds for the full directory.

### Usability and mobile

- fully qualified name: `ift-ts:web:status:2027q1-community-curation:usability-mobile`
- owner: JulesFiliot
- status: not started
- start-date: 2027/01/01
- end-date: 2027/03/31

#### Description

Make the dapp clear and usable on desktop and phones. Phones never get the mobile layout, visitors without a browser wallet get no explanation when they connect, several sort options give the wrong order, and the menus and dialogs do not work properly with a keyboard. Add the usability requests from Status to this task once they are shared.

#### Deliverables

- A working mobile layout, with direct links to votes and communities, checked on real iOS and Android phones.
- A clear message for visitors without a wallet.
- Proposal, awaiting Volo's feedback: support WalletConnect, so people can vote from a regular phone browser using their wallet app.
- Correct sorting, search, and empty states, and a reason shown on disabled buttons.
- Keyboard access, dialog focus, labels, and contrast fixed, with an accessibility test report.
- Favicon, page titles, link previews, a 404 page, and the current Status logo and colours.
