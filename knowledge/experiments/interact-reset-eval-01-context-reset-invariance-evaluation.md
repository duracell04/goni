---
id: "INTERACT-RESET-EVAL-01"
title: "Context-reset invariance evaluation"
type: "experiment"
status: "draft"
implementation_state: "not_applicable"
proposition: "Evaluate whether successive context replacements preserve declared interaction invariants and maintain task-conditioned semantic and operational performance within pre-registered tolerances."
domains: ["research","memory","system","software"]
aliases: []
relations: [{"type":"tests","target":"INTERACT-CONT-01"},{"type":"tests","target":"INTERACT-ROLLOVER-01"},{"type":"refines","target":"CTX-COMP-EVAL-01"}]
sources: ["SRC-WU2025-LONGMEMEVAL","SRC-LIU2023-LOST-MIDDLE","SRC-ANTHROPIC2025-LONG-RUNNING-HARNESS"]
artifacts: []
uncertainty: "Planned evaluation, no GONI results. Tolerances, sample sizes and workload distributions require preregistration."
legacy: []
---

# Context-reset invariance evaluation

## Definition and formal criterion

Context-reset invariance is a proposed engineering property, not an established term. For a declared state X, reconstruction T_k after k resets and exact invariants I_j, require I_j(T_k(X)) = I_j(X), except authorised intervening events. For stochastic task quality Q, define D_k = E[Q_ref] - E[Q_k] and require D_k <= epsilon for a pre-registered task-specific tolerance. Report uncertainty and critical failures; identical model outputs are not required.

## Experimental design

Test 0, 1, 10, 100 and, where meaningful, 1,000 resets. Match model/version, permissions, task sequences, resource budgets and tools. Repeat stochastic runs. Compare full transcript where feasible, truncation/recent turns, rolling summary or provider compaction, fixed top-K RAG and governed rollover. Use independently specified gold states when no-reset full history exceeds context. Separate reset effects, history growth and model migration. Include conflicting updates, exact quotations, long-range dependencies, project boundaries, deletion, revoked permissions, interrupted work and ambiguous external outcomes.

| Dimension | Metric |
| --- | --- |
| Logical | Identity stability, event/checkpoint integrity, replay consistency |
| Semantic | Recall, grounded answers, provenance, temporal and multi-session reasoning, abstention |
| Authority | Constraint retention, permission expansion and cross-scope leakage violations |
| Operational | Receipt/outcome agreement, lost progress, task resumability, duplicate side effects |
| Lifecycle | Revocation/deletion compliance across source and derived representations |
| Efficiency | Tokens, latency percentiles, indexing/checkpoint overhead, storage growth, manual reconstruction effort |

LongMemEval supplies a memory evaluation taxonomy, not a rollover benchmark. Report absolute and relative quality, costs, latency, confidence intervals and failure distributions by task/reset count. Include workloads in which full context outperforms retrieval. Critical authority violations and duplicate consequential actions must not be averaged away.

A lost binding requirement, stale superseded fact treated as current, duplicate consequential action or access to revoked material is a counterexample to the corresponding invariant. Excess semantic degradation defeats the approximate criterion. Finite tests cannot establish indefinite correctness.
