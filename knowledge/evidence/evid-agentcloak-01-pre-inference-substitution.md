---
id: "EVID-AGENTCLOAK-01"
title: "Source claim: AgentCloak pre-inference substitution"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "InCountry advertises a self-hosted OpenAI-compatible proxy that substitutes sensitive spans before external inference and restores originals after inference."
domains:
- "research"
- "software"
- "policy"
- "network"
aliases: []
relations:
- type: "supports"
  target: "DISC-PROJ-01"
sources:
- "SRC-INCOUNTRY2026-PREROUTER"
artifacts: []
uncertainty: "First-party description; full source, actual outbound traffic, mapping isolation, licensing continuity and independent benchmarks unverified."
legacy: []
---

# Source claim: AgentCloak pre-inference substitution

The indexed product page describes a Rust Docker proxy, pluggable GLiNER models, reversible substitution and a mapping store. It advertises up to 80% savings, about 100 ms transit, a free first month and a fee tied to inference spend. Its English detection statistic is ambiguously described as a false-negative rate, not verified recall. It proposes widening eligible providers by relaxing zero-retention restrictions.

The commercial example motivates separation of data custody and computation, not adoption. No evidence here establishes complete mediation, absence of indirect identifiers, correct restoration, anonymity or lower total cost. Direct reopening of the technical documentation failed in this review. Independently verify runtime behavior and commercial terms before considering deployment.
