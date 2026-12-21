---
id: GONI-SYNTHESIS-MULTIMODAL-HARNESS-01
title: Multimodal interfaces, harnesses and hardware
type: synthesis
status: draft
implementation_state: specified_only
proposition: A multimodal interface can improve access to a delegated workflow when
  its capture hardware, agent harness and authority boundaries are independently specified
  and evaluated.
domains:
- harness
- hardware
- product
aliases: []
relations:
- type: synthesizes
  target: GONI-EVIDENCE-SKYDIVE-20261221
- type: synthesizes
  target: GONI-SPEC-MULTIMODAL-INTENT-01
- type: synthesizes
  target: GONI-EXPERIMENT-MULTIMODAL-INTENT-01
- type: synthesizes
  target: GONI-THESIS-6EEDBBFB7874
- type: synthesizes
  target: GONI-IMAP-216164F1995B
sources:
- SRC-OPENAI2026-SKYDIVE
- SRC-AMERSHI2019-HUMAN-AI-INTERACTION
- SRC-LIN2026-AGENTIC-HARNESS-ENGINEERING
artifacts: []
uncertainty: The link from desktop product claims to GONI design is an inference.
  The value of a dedicated peripheral and the feasibility of the proposed harness
  remain open.
legacy: []
---

# Multimodal interfaces, harnesses and hardware

Skydive provides a contemporary example of a desktop agent that combines perception, voice and interactive control. Its reported timings motivate measurement of the full interaction loop. They provide no evidence that a particular GONI implementation meets its contracts.

The harness connects a replaceable model to context, tools and execution. Its design should make the version, predicted effect, traces and evaluation of changes inspectable. Lin and colleagues report an approach to coding-harness evolution. Transfer to delegated personal workflows remains an empirical question.

A dedicated device may offer a convenient capture control or a physical trust anchor. Each is a distinct claim. A peripheral can supply input without holding policy, credentials or durable memory. A trust anchor requires a specified threat model and evidence about key storage, pairing, update integrity, recovery and physical access. Added cost, maintenance and accessibility constraints may outweigh a convenience gain.

The proposed intent boundary and evaluation describe how to investigate these choices. User interruption and review are design goals whose effectiveness must be measured in context.
