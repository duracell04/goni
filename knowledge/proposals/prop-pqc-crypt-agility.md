---
id: PROP-PQC-CRYPT-AGILITY
title: Cryptographic agility for GONI’s long-lived data
type: proposal
status: draft
implementation_state: specified_only
proposition: GONI should evaluate cryptographic migration paths first for exposed data flows whose confidentiality must survive for a long time.
domains:
- software
- cryptography
- privacy
aliases: []
relations:
- type: refines
  target: GONI-SPEC-1F99F78D930A
- type: derived_from
  target: EVID-PQC-HARVEST-NOW
- type: depends_on
  target: GONI-IMAP-060B0B445EF3
sources:
- SRC-NIST-IR-8547
- SRC-NIST-FIPS-203
- SRC-NIST-FIPS-204
- SRC-IETF-RFC-10024
artifacts: []
uncertainty: The blueprint leaves component inventories, library support, interoperability, performance, and any approved migration sequencing to future validation.
legacy: []
---

# Cryptographic agility for GONI’s long-lived data

Extend the design review of encrypted storage and communication by mapping sensitive data flows and their required confidentiality lifetimes. Review remote access, API connections, and mesh traffic for how keys are established. Review backups, exports, and device-to-device handoff for how any stored payload key is protected. Treat signature use in updates, identity, and receipts as a separate integrity question. The review should identify where copies may exist outside the owner’s control.

Evaluate standardized, maintained mechanisms in supported libraries. RFC 10024 specifies hybrid TLS 1.3 key agreement as one possible transport reference. A later design decision would have to account for compatible peers, negotiation and fallback policy, any costs on constrained devices, and a plan to replace the mechanism if standards or dependencies change. An initial validation could compare two interoperable implementations, measure handshake costs, and check what a client actually negotiates across representative deployment boundaries.

This is a draft proposal at the boundary of the existing encryption specification. The design question concerns GONI’s classical clients and services. Its rationale is to protect long-lived information and make future cryptographic migrations feasible within GONI’s classical MVP compute model.
