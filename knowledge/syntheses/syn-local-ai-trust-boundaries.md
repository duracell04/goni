---
id: "SYN-LOCAL-AI-TRUST-BOUNDARIES"
title: "Local AI hardware-software trust boundaries"
type: "synthesis"
status: "draft"
implementation_state: "not_applicable"
proposition: "The confidentiality, autonomy and integrity of local AI depend on the composition of hardware, network, credential and authority boundaries."
domains: ["system","hardware","software","security","network"]
aliases: []
relations: [{"type":"synthesizes","target":"PRIN-ADVERSARIAL-DISCOVERABILITY"},{"type":"synthesizes","target":"PRIN-LOCALITY-NOT-AUTHORITY"},{"type":"synthesizes","target":"GONI-DECISION-81614B66F11B"},{"type":"synthesizes","target":"GONI-DECISION-E5B906550794"},{"type":"synthesizes","target":"GONI-SYNTHESIS-18572468767C"},{"type":"synthesizes","target":"GONI-PRINCIPLE-E216CB231421"},{"type":"synthesizes","target":"GONI-SPEC-31F371FDA554"},{"type":"synthesizes","target":"EVID-PLATFORM-FIRMWARE-RESILIENCE"},{"type":"synthesizes","target":"EVID-CT-METADATA-TRADEOFF"}]
sources: ["SRC-NIST800207-ZERO-TRUST","SRC-NIST800193-FIRMWARE","SRC-DOCKER-DAEMON-PROTECTION","SRC-RFC9162-CT","SRC-SALTZER1975-PROTECTION"]
artifacts: []
uncertainty: "Explanatory synthesis; candidate controls need threat-model review, pinned implementation and tests."
legacy: []
---

# Local AI hardware-software trust boundaries

Read the linked atomic nodes as the authority for their respective propositions. Consider the cognitive layer (model and untrusted inputs), authorization layer (policy/capability issuer), execution layer (tool sandbox and credential broker), OS layer (kernel, drivers, network gate), platform firmware and physical hardware. Separate ordinary inference from effectful execution and control-plane management.

A dependency/authorization graph can represent components, identities, credentials, resources and permitted flows; directed reachability from an assumed compromised component is a conservative first-pass blast-radius indicator, not a calibrated probability. Credentials, management sockets, update channels and administrative identities may bridge otherwise isolated workloads. Hardware roots of trust, memory protection, isolation, secure updates and recovery are candidates, not established properties. Logs and receipts should distinguish integrity, completeness, access control and verification independence.

Economic intuition: for an illustrative homogeneous independent-target model, expected profit is N(pV-c)-F (number of targets, success probability, conditional value, marginal cost and fixed cost). This is a conceptual model of scale, not a measured attacker forecast. Defensive benefit should be evaluated against lifecycle and enforcement costs. Public observability can support defensive inventory as well as adversarial discovery.
