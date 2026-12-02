---
id: "DISC-PROJ-01"
title: "Task-conditioned disclosure projection"
type: "proposal"
status: "draft"
implementation_state: "specified_only"
proposition: "For delegated inference, compile a task-sufficient disclosure projection with independently authorized egress and restoration, rather than expose underlying private state to every eligible model."
domains:
- "research"
- "software"
- "policy"
- "network"
aliases: []
relations:
- type: "refines"
  target: "CTX-COMP-01"
- type: "depends_on"
  target: "GONI-SPEC-8259DA2655B6"
- type: "depends_on"
  target: "GONI-SPEC-72AF31BE9C0E"
- type: "depends_on"
  target: "GONI-SPEC-272CDB71E1A3"
sources:
- "SRC-SALTZER1975-PROTECTION"
- "SRC-KROHN2007-FLUME"
- "SRC-MA2025-ALSA"
- "SRC-DEUSSER2026-ANONUTILITY"
- "SRC-YERMILOV2023-PSEUDONYMIZATION"
artifacts: []
uncertainty: "Proposed extension to existing ContextPack and Network Gate contracts. Semantic sufficiency and residual disclosure risk depend on task, adversary and provider."
legacy: []
---

# Task-conditioned disclosure projection

## Abstract and research question

Can a local-first delegation system separate custody of private information from computation over a task-sufficient representation while preserving correctness, authority and economic optionality? This is a proposed extension to the existing Context Plane and Network Gate, not another architectural plane.

## Theoretical lineage

Saltzer and Schroeder's least privilege and complete mediation motivate separate release authority; Krohn et al.'s information-flow control motivates labelled flows and explicit declassification. CTX-COMP-01 already compiles a governed working set from durable state. Recent privacy–utility studies motivate treating semantic distortion and disclosure jointly (EVID-DISC-UTILITY-01). These connections are architectural reasoning, not evidence of Goni implementation.

## Conceptual model

Let X denote private inputs, w the Work Order, p applicable policy and threat model, and r a candidate execution route. A trusted compiler creates Z = T(X,w,p,r) with an optional scoped local mapping K. The authorized model processes Z; a trusted local component validates the candidate result and resolves references using K only when permitted. Transformations include omission, field projection, generalization, redaction, typed stable pseudonyms and local computation of derived features.

Select (T,r) to minimize expected total cost per accepted task (preprocessing, inference, latency, failures, review and operation), subject to independently authorized destination, purpose, data labels and retention, task-quality floor and evaluated residual-disclosure bound for the named threat model. Hard policy constraints cannot be exchanged for savings. If no route satisfies them, use permitted local computation, seek explicit authority or defer. No universal thresholds are adopted.

## Proposed contract

- Minimize before substituting. Preserve type, entity equality, relationships and task-relevant facts. If an identity, numeric amount, date or jurisdiction affects the answer, compute the relevant operation locally or select a route authorized for the underlying information. Restoring strings cannot repair reasoning performed on false facts.
- Use schema-aware deterministic allowlists, field projection and validation first. Probabilistic recognition supplements structured protection; a missed entity is not necessarily observable. Uncertainty can trigger private routing or escalation, never automatic authority to downgrade labels.
- Reuse IFC and declassification rules and the Network Gate to mediate final serialized requests. Include system/developer prompts, history, retrieved content, attachments, tool calls/results, retries, logs, telemetry and streaming within a declared supported boundary; deny unsupported paths rather than pass them silently.
- Keep mappings inside the approved trust boundary, tenant/task scoped, protected at rest, least-privilege, collision-checked and subject to expiry/deletion. Typed references and output validation prevent arbitrary model text from granting restoration or tool authority. Cache keys, repeated pseudonyms and logs may introduce linkability.
- Preserve labels until authorized release. Rare facts, context, combinations and metadata can identify people or reveal confidential information after substitution. Retention, residency and contractual constraints remain independent; no automatic ZDR relaxation.
- Record policy and transformer versions, source refs, destination, transformation class, risk decision, route and verification result in scoped receipts without raw secrets or unnecessary mapping material.

## Alternatives and limitations

Deterministic local formatting/extraction may dominate for simple tasks; local/private inference may dominate when original facts are necessary. Confidential computing and cryptographic privacy methods have distinct assumptions. Substitution is neither differential privacy nor encrypted inference. Vendor adapters are replaceable options only after evidence and authorization; EVID-AGENTCLOAK-01 records one commercial example. EXP-DISC-PROJ-01 specifies falsification.

Status: specified only. No implementation, provider choice, policy change or new infrastructure is authorized.
