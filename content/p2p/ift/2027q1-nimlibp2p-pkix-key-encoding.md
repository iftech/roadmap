---

title: PKIX and PKCS#8 Key Encoding Evaluation
tags:
  - "2027q1"
  - "p2p"
  - "ift"
draft: false
description: Review the proposed PKIX public key and PKCS#8 private key encodings and assess what adoption would require in nim-libp2p.

---

`ift-ts:p2p:ift:2027q1-nimlibp2p-pkix-key-encoding`

## Description

Review the proposed PKIX public key and PKCS#8 private key encodings and assess what
adoption would require in nim-libp2p.

## Task List

### Peer Identity Compatibility

* fully qualified name: `ift-ts:p2p:ift:2027q1-nimlibp2p-pkix-key-encoding:assessment`
* owner: not assigned yet
* status: not started
* start-date: 2027/01/01
* end-date: 2027/03/31

#### Description

Review the main proposal and its follow-up. Map the effects on key import and export,
existing Peer IDs, stored identities, and interoperability. Identify relevant support
in existing libraries and the test vectors needed for a future implementation.
[libp2p/specs#711](https://github.com/libp2p/specs/pull/711),
[libp2p/specs#717](https://github.com/libp2p/specs/pull/717).

#### Deliverables

- Written compatibility assessment and recommendation on when to adopt the proposals.
- Tracked implementation and interoperability follow-ups if adoption is recommended.
