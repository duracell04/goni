---
id: GONI-EXPERIMENT-MULTIMODAL-INTENT-01
title: Multimodal intent and harness evaluation
type: experiment
status: draft
implementation_state: not_applicable
proposition: A proposed controlled comparison measures whether multimodal input and
  bounded harness design improve task outcomes while preserving user control.
domains:
- evaluation
- harness
- hardware
aliases: []
relations:
- type: tests
  target: GONI-SPEC-MULTIMODAL-INTENT-01
sources:
- SRC-AMERSHI2019-HUMAN-AI-INTERACTION
- SRC-LIN2026-AGENTIC-HARNESS-ENGINEERING
artifacts: []
uncertainty: No experiment has been run. Sample size, thresholds and device availability
  are to be determined before evaluation.
legacy: []
---

# Multimodal intent and harness evaluation

Compare text, phone audio and an optional paired peripheral on matched tasks. Randomize input order within participants and use held-out tasks. Keep the model, tools and policy fixed for the input comparison. In a second comparison, hold inputs fixed and vary one harness component at a time.

Measure task success, time to usable result and tail latency, correction effort, capture failures, unintended effects and user ability to interrupt. Include background noise, disconnected devices, ambiguous requests, replayed events, conflicting instructions in observed content and tool timeouts. Record device, model, harness revision and test conditions.

Set acceptance thresholds and a stopping rule before collecting data. Report errors and subgroup limitations alongside aggregate metrics. Reject a proposed change if it violates the defined action boundary or degrades the agreed safety measures. Retain a reproducible comparison and rollback path for any accepted harness change.
