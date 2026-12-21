---
id: GONI-EVIDENCE-SKYDIVE-20261221
title: Skydive launch claims and evaluation boundary
type: evidence
status: draft
implementation_state: not_applicable
proposition: OpenAI reports lower interaction latency and shorter desktop task times
  for Skydive under its own evaluation conditions. These observations motivate evaluation
  of the interaction loop without establishing GONI performance.
domains:
- research
- harness
- product
aliases: []
relations: []
sources:
- SRC-OPENAI2026-SKYDIVE
artifacts: []
uncertainty: The results are vendor-reported, model- and task-dependent. Independent
  replication, deployment costs, and transfer to GONI hardware or workflows remain
  open.
legacy: []
---

# Skydive launch claims and evaluation boundary

OpenAI's December 2026 launch describes a desktop interface that accepts speech or text, observes a live desktop feed and operates applications while the user can interrupt. OpenAI reports 17× and 26× faster response times for two settings relative to its existing computer-use mode with the same model. On its OSWorld 2.1 evaluation it reports roughly 2 minutes versus 11 minutes per task, with similar accuracy.

The response-time ratio and task-completion ratio describe different measures. The comparison is an OpenAI evaluation of its own product. It does not establish a universal speedup, offline operation, reliability in consequential workflows, or compatibility with GONI.

The observation motivates measuring capture, interpretation, action, and recovery separately. A live interface can reduce interaction delay while adding costs for sensing, inference, supervision and privacy.
