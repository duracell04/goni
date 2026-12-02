---
id: "EXP-DISC-PROJ-01"
title: "Task-conditioned disclosure projection evaluation"
type: "experiment"
status: "draft"
implementation_state: "not_applicable"
proposition: "Compare transformations and permitted routes under matched workloads to test exposure, task correctness and accepted-task economics."
domains:
- "research"
- "software"
- "policy"
- "network"
aliases: []
relations:
- type: "tests"
  target: "DISC-PROJ-01"
- type: "refines"
  target: "CTX-COMP-EVAL-01"
- type: "refines"
  target: "EVID-ROUTE-01"
sources:
- "SRC-MA2025-ALSA"
- "SRC-DEUSSER2026-ANONUTILITY"
- "SRC-YERMILOV2023-PSEUDONYMIZATION"
artifacts: []
uncertainty: "Planned evaluation; no measurements, implementation or approved thresholds."
legacy: []
---

# Task-conditioned disclosure projection evaluation

## Hypotheses

H1: On identity-insensitive tasks, task-conditioned minimisation and scoped references reduce disclosure without material loss of accepted-task quality. H2: Uniform substitution harms identity-, date-, amount- or jurisdiction-dependent tasks more than task-conditioned projection. H3: Routing only lowers accepted-task cost when savings exceed preprocessing, retries and assurance overhead.

## Design

Use synthetic, domain-neutral fixtures exclusively. Compare raw synthetic reference, local-only inference, deterministic field allowlist, blanket redaction, stable pseudonyms and task-conditioned projection. Hold task, facts, model version, sampling budget and authority constant; first isolate transformation effects, then compare eligible routes at equivalent quality. Capture actual outbound bytes at a controlled mock endpoint. Include drafting, classification, exact calculation, entity-specific lookup, multilingual and unstructured inputs, attachments, role messages, tool calls, streaming, retries, logs, cross-tenant collisions, expired references, output paraphrase, contextual re-identification and unauthorized restoration attempts.

## Measures and falsification

Report entity recall and precision by class/language, direct/contextual disclosures under an explicit adversary, request-level leaks and confidence intervals, entity/relationship consistency, task success, numeric and citation fidelity, wrong restorations, unauthorized releases/actions, p50/p95 latency, cache rates, retry costs and cost per accepted task. Stratify by workload/model. An illustrative independent 99% per-entity recall assumption implies 1−0.99^100 ≈ 63.4% probability of at least one miss across 100 entities; this is not a measured vendor result, and correlated errors and actual harmful disclosures differ.

Pre-register quality non-inferiority margins, residual-disclosure bounds and test power; any unauthorized release or authority violation fails the tested control. Zero observed failures is not proof of zero future risk. Preserve negative results and compare existing retention safeguards before any authorized change. No implementation promotion without pinned code, fixtures, results and assurance boundary.
