---
status: "draft"
aliases: []
artifacts: []
legacy: []
id: "EXP-EPISTEMIC-INDEPENDENCE-01"
title: "Matched evaluation of judgment independence and evidence freshness"
type: "experiment"
implementation_state: "not_applicable"
proposition: "A bounded randomized evaluation should compare evidence-refresh and judgment-provenance controls with conventional document retrieval and ordinary agent assistance, measuring independence, evidence quality, correction handling and overhead separately."
domains: ["research","evaluation","memory","governance"]
relations: [{"type":"tests","target":"PROP-EPISTEMIC-INDEPENDENCE-01"},{"type":"derived_from","target":"EVID-HERDAGDELEN2026-JUDGMENT-CALLS"}]
sources: ["SRC-HERDAGDELEN2026-JUDGMENT-CALLS"]
uncertainty: "Planned evaluation; no results or implementation evidence. Proposed metrics are operational proxies, not direct measurements of internal beliefs."
---

# Matched evaluation of judgment independence and evidence freshness

## Design

Start with a small synthetic corpus and tasks with two defensible methodological options, documented source revisions and controlled publication/correction/retraction events. Match task, model, tools, permissions and compute budgets. Randomize agent recommendation direction independently of ground truth or defensibility. Compare ordinary assistance with prior human criteria capture, balanced alternatives and assumption provenance; separately vary conventional document retrieval versus versioned knowledge-unit retrieval. Capture the initial human position where feasible. Defer costly real-model runs until instrumentation and synthetic verification are stable.

## Measures

- Agreement with randomized agent preference, direction-dependent switching, assumption attribution, independent blinded decision-quality assessment.
- Sensitivity to valid alternatives, correlated agreement and errors under shared versus independently varied model/retrieval policies.
- Publication-to-query latency (including p95), stale/corrected/retracted retrieval, revision traceability, correction review coverage and access-control consistency.
- User effort, elapsed time, token/compute consumption and quality-adjusted cost.

Predefine outcomes, exclusion rules and acceptable trade-offs. Report uncertainty and failed cases. Successful synthetic tests would not establish production enforcement or scientific validity. No experiment results are claimed.
