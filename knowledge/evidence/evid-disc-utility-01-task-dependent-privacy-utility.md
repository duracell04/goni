---
id: "EVID-DISC-UTILITY-01"
title: "Source claim: task-dependent privacy–utility trade-off"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "Research reports that sanitization effects vary by transformation, task and model, motivating matched evaluation."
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
- "SRC-MA2025-ALSA"
- "SRC-DEUSSER2026-ANONUTILITY"
- "SRC-YERMILOV2023-PSEUDONYMIZATION"
artifacts: []
uncertainty: "Abstract-level review; results are author-reported, not independent reproduction or Goni security evidence."
legacy: []
---

# Source claim: task-dependent privacy–utility trade-off

Yermilov et al. (2023) compare rule-based and model-based pseudonymisation for classification and summarization. Ma et al. (KDD 2025) propose transformation selection according to privacy risk, contextual importance and task relevance; their abstract reports favorable comparisons. Deußer et al. (September 2026 preprint) compare five models over eleven benchmarks and report strongly task-dependent performance; reversible entity-consistent methods generally retain more utility than simple redaction in their evaluation.

## Interpretation and limits

These reports motivate measuring disclosure and semantic fidelity separately and choosing task-specific transformations. They do not establish that semantic similarity ensures privacy or that any model-derived risk score can confer release authority. This is an abstract-level evidence record, not a full systematic review, security audit or transferable numerical threshold.
