---
id: GONI-PROPOSAL-TASK-DISCLOSURE
title: Task-dependent information disclosure for delegated inference
type: proposal
status: draft
implementation_state: specified_only
proposition: External inference should receive a task-sufficient representation selected under an independently enforced disclosure policy.
domains: []
aliases: []
relations:
- type: refines
  target: GONI-SYNTHESIS-71687C42E704
sources: []
artifacts: []
uncertainty: Semantic sufficiency, contextual leakage and operating costs require empirical evaluation.
legacy: []
---

# Task-dependent information disclosure for delegated inference

## Abstract

A local-first delegation system may separate custody of sensitive information from computation over task-relevant representations. This proposal refines the existing Council data minimization protocol; it does not replace the Network Gate, egress modes or approval corridors. Reversible substitution is one candidate transformation, not a privacy guarantee.

## Research question and theoretical framework

For task T, context X, transformation g, provider M and authorised restoration h, seek a representation Z = g(X,T) that minimizes disclosure and total execution cost subject to acceptable task utility U(h(M(Z)),T), explicit provider eligibility and policy constraints. Compare with local inference and approved untransformed remote inference. Utility and leakage are task- and adversary-dependent; a sufficient representation for drafting may be insufficient for legal or quantitative reasoning. This is related conceptually to the information bottleneck (Tishby, Pereira and Bialek, 1999, https://arxiv.org/abs/physics/0004057) and least privilege (Saltzer and Schroeder, 1975, https://doi.org/10.1109/PROC.1975.9939); these theoretical antecedents do not establish empirical performance for LLM delegation.

## Proposed mechanism

Omit irrelevant context first. Use deterministic schema-level rules for known protected fields, then local probabilistic detection for unstructured text. Preserve referential consistency, quantities and relations when necessary and permitted. Keep mapping state within the authorised trust boundary, scoped by tenant and task. Apply policy to every egress channel, including system messages, attachments, tool calls, logs and telemetry. Restore only authorised outputs; never grant the external model unrestricted mapping access. Route locally, use an approved restricted provider, or request explicit approval when transformation cannot preserve necessary semantics. Existing receipts should record policy version, transformation class and routing rationale without exposing original values.

## Objections and limitations

A missed entity can escape a fail-closed processing pipeline. Under an illustrative independent per-entity recall r, probability of at least one miss among n entities is 1-r^n; correlated errors invalidate this simple model. Context can reidentify individuals without direct identifiers. Reversible substitution is pseudonymisation, not proof of anonymity. Incorrect synthetic dates or amounts can change reasoning irreversibly. Mapping compromise, cross-tenant collisions, prompt injection, tool-mediated egress and provider retention remain threats. Do not relax existing retention or jurisdiction controls merely because a filter is present.

## Proposed evaluation (not evidence)

Use synthetic domain-neutral multilingual tasks with seeded sensitive entities and ground-truth outputs. Compare local, approved remote, deterministic redaction and reversible substitution arms under matched model/task conditions where feasible. Capture exact outbound payloads using a mock endpoint. Measure direct and contextual disclosure, task success, semantic distortion, restoration correctness, latency, retries and total cost per accepted task. Include adversarial prompts, attachments, tool calls and tenant-isolation tests. Pre-register acceptable utility degradation and leakage thresholds by task class; reject deployment when policy constraints fail or marginal benefits do not justify costs. No experiments have been run.

## Motivating industry observation and provenance

The 2 December 2026 research discussion considered InCountry's AgentCloak Pre-Router (https://docs.incountry.com/agentcloak/agentcloak-pre-router/ and https://incountry.com/products/pre-router/), a reported self-hosted reversible-substitution gateway. Vendor claims of up to 80% savings and approximately 100 ms overhead are unverified; preview expiry, limited default detection and prompt coverage require rechecking. This is an illustrative commercial antecedent, not evidence of GONI implementation or security. Bibliographic URLs are provisional references pending canonical source-record registration and source review.
