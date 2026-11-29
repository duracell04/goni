---
id: "EVID-CT-METADATA-TRADEOFF"
title: "Certificate transparency creates verifiability and metadata disclosure"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "Public certificate logs enable independently inspectable issuance metadata while revealing certified identifiers."
domains: ["network","research"]
aliases: []
relations: [{"type":"supports","target":"PRIN-ADVERSARIAL-DISCOVERABILITY"},{"type":"supports","target":"SYN-LOCAL-AI-TRUST-BOUNDARIES"}]
sources: ["SRC-RFC9162-CT"]
artifacts: []
uncertainty: "RFC 9162 is experimental; public certificate logging does not cover every private certificate and inclusion does not prove endpoint reachability or log completeness across split views."
legacy: []
---

# Certificate transparency creates verifiability and metadata disclosure

RFC 9162 specifies append-only Merkle trees, signed tree heads, inclusion and consistency proofs for public auditing of certificates and precertificates. Certified hostnames may become observable independently of an application's announcement. TLS protects data in transit but does not hide this metadata.

For receipts, distinguish proof that a committed item is included from proof that every relevant effect was recorded. Consistency verification requires an appropriate observer/checkpoint model; append-only structure alone is insufficient. Sensitive receipt payloads should not be published merely to obtain verifiability. This is an architectural analogy, not evidence of a GONI implementation.
