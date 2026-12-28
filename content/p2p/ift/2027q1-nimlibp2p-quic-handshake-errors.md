---

title: QUIC Handshake Error Propagation
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Surface QUIC handshake CRYPTO_ERROR results from nim-lsquic to the nim-libp2p dial API.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-quic-handshake-errors`

## Description

Surface QUIC handshake CRYPTO_ERROR results from nim-lsquic to the nim-libp2p dial API.

## Task List

### Report Handshake Errors to Dialers

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-quic-handshake-errors:dial-errors`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Verify whether LSQUIC's existing callbacks expose the transport error code for
certificate rejection at the point nim-lsquic resolves a dial. If the public API
needs a change, propose it upstream in litespeedtech/lsquic.
[LSQUIC public API](https://github.com/litespeedtech/lsquic/blob/master/include/lsquic.h).

Expose the handshake error in nim-lsquic and update nim-libp2p so the dial reports a
QuicTransportDialError on certificate rejection. Replace the current wait-for-close
assertion with a direct assertion on the dial result.
[nim-libp2p#3606](https://github.com/iftech/nim-libp2p/issues/3606).

#### Deliverables

- Documented result of the LSQUIC API check and an upstream issue or draft PR
  if the public API needs a change.
- Linked nim-lsquic and nim-libp2p PRs that propagate and consume the error.
- Regression test for a rejected certificate and verification that a valid handshake
  still completes.
