---
id: "EXP-PROACTIVE-INTERVENTION-DIARY-2026"
title: "Field evaluation of proactive interventions"
type: "experiment"
status: "draft"
implementation_state: "specified_only"
proposition: "Evaluate proactive agents on net user value and policy compliance rather than activity or notification volume."
domains: ["research","product"]
aliases: []
relations: [{"type":"tests","target":"GONI-SYNTHESIS-1C9A676C6497"},{"type":"tests","target":"GONI-SYNTHESIS-F0626F7EFE2C"},{"type":"derived_from","target":"EVID-DOT-CALENDAR-DISCREPANCY-2026"}]
sources: []
artifacts: []
uncertainty: "Proposed protocol only; no measurement or successful experiment claimed."
legacy: []
---

# Field evaluation of proactive interventions

## Research question

When should an agent observe, reason further, defer, notify, propose, delegate or execute under uncertainty, resource budgets and permission boundaries?

## Protocol

Voluntarily record redacted intervention traces: timestamp, task ID, antecedent standing responsibility, observed change and evidence, visible trigger, inferred goal and uncertainty, proposed/actual action, authority, urgency, acceptance/correction/deferral/undo, eventual outcome. Separate actual effects from proposals and observed quantities from estimates. Record missed opportunities through periodic independent review of a small sample.

Measure relevance, correctness, timing, time saved, action regret, false interruption rate, missed opportunities, time-to-resolution, attention cost, compute and energy costs where observable, and permission violations. Compare with reactive and fixed-schedule baselines under matched tasks, plus notify/propose/act/defer policy variants. Start with cheap synthetic scenarios before expensive real-agent trials. An initial scenario is a changed external deadline conflicting with stale calendar state.

## Acceptance criteria

Reproducible scenario definitions, traceable ground truth, explicit outcome labels, baseline comparisons, and stated privacy/authority boundaries. Assess missed opportunities as well as false positives. Do not equate silence with failure. Keep raw personal traces private; publish sanitized or aggregate results only.
