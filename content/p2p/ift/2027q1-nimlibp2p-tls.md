---

title: Libp2p TLS 1.3 Secure Channel
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Add an opt-in TLS 1.3 secure channel for TCP to interoperate with libp2p peers that support TLS.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-tls`

## Description

Add an opt-in TLS 1.3 secure channel (/tls) for TCP to interoperate with libp2p peers that
support TLS.

## Task List

### TLS Negotiation and Interoperability

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-tls:secure-channel`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Use an established TLS backend to implement the libp2p TLS handshake, certificate
validation, and Peer ID binding. Integrate TLS selection with the TCP upgrader and
retain the existing Noise configuration by default.
[Libp2p TLS specification](https://github.com/libp2p/specs/blob/master/tls/tls.md).

#### Deliverables

- Opt-in TLS configuration with a documented TCP example.
- Bidirectional interoperability results with at least one other libp2p implementation,
  including successful peer authentication and rejection of a mismatched Peer ID.
