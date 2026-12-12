---
id: "INTERACT-CONT-01"
title: "Interaction–Inference Decoupling Principle"
type: "principle"
status: "draft"
implementation_state: "specified_only"
proposition: "The logical persistence, semantic continuity and operational recoverability of a longitudinal human–AI interaction should be decoupled from the capacity and lifecycle of individual inference contexts through governed, persistent and dynamically reconstructable interaction state."
domains: ["memory","system","software","product"]
aliases: []
relations: [{"type":"refines","target":"GONI-DECISION-FEB39440C565"},{"type":"refines","target":"GONI-THESIS-B09E3475FE2C"},{"type":"depends_on","target":"GONI-DECISION-5E17F1A4D2EE"},{"type":"depends_on","target":"CTX-COMP-01"}]
sources: ["SRC-DENNING1970-VIRTUAL-MEMORY","SRC-DENNING1968-WORKING-SET","SRC-PACKER2023-MEMGPT","SRC-LEWIS2020-RAG","SRC-LIU2023-LOST-MIDDLE","SRC-WU2025-LONGMEMEVAL"]
artifacts: []
uncertainty: "Normative design principle, not an established theorem or claim of novelty. Semantic continuity remains probabilistic; storage, privacy, retention, cost and task budgets remain finite."
legacy: []
---

# Interaction–Inference Decoupling Principle

## Proposition and scope

A finite context window constrains individual inference operations. It should not by itself terminate an otherwise authorised interaction. The harness owns continuity; inference operates on a bounded reconstructed working set. A stable interaction identity can span successive inference frames, processes, sessions and model versions, subject to retention, authority and resource policy.

| Property | Meaning |
| --- | --- |
| Logical continuity | Stable interaction identity and recoverable ordered history across inference-frame replacements. |
| Semantic continuity | Relevant historical facts, meanings, requirements and decisions remain recoverable and correctly interpreted, including supersession. |
| Operational continuity | Work Orders, obligations, action receipts, permissions and execution state remain recoverable and reconcilable. |

Preservation of identity or transcript storage alone does not establish semantic or operational continuity. Decoupling concerns lifecycle and state ownership, not statistical independence or independence of model performance from available evidence.

## Formal model

Let H_t be the authorised historical event record, S_t the governed interaction/work state, q_t the current request, P_t the current visibility and authority policy, B_t the context budget, and R the retrieval and compilation function.

    C_t = R(H_t, S_t, q_t, P_t; B_t)
    tokens(C_t) + output_reserve_t + reasoning_reserve_t <= B_t
    y_t ~ M_t(. | C_t)

Reserve accounting is runtime-dependent. The durable history may grow far beyond B_t. State transitions S_(t+1) = U(S_t, accepted_events, receipts, P_t) are governed outside inference; a model proposal does not itself constitute an authoritative transition. Additional authorised turns should remain possible irrespective of historical token volume, within finite system resources. Arbitrary tasks are not guaranteed solvable at fixed cost.

## Academic grounding

Denning (1968, 1970) provides working-set and virtual-memory precedents. The analogy is architectural: virtual address translation is determinate, while semantic evidence selection is uncertain. Lewis et al. (2020) establish retrieval-augmented generation for knowledge-intensive tasks; retrieval is only one component of continuity. Packer et al. (2023) directly propose hierarchical virtual context management and evaluate multi-session conversation and document tasks. Liu et al. (2024; 2023 preprint) report position-dependent long-context performance in evaluated tasks. Wu et al. (2025) establish a benchmark covering information extraction, multi-session reasoning, temporal reasoning, knowledge updates and abstention.

The GONI contribution is an explicit draft interaction-level contract over its existing Memory, Context, Control and Harness abstractions, linking lifecycle decoupling to authority and recovery. It does not claim priority over virtual context management or persistent-agent research.

## Product and economic implications

A product requiring manual migration solely because its current inference context is exhausted exposes an implementation constraint at the interaction boundary, a leaky abstraction. This is a conditional product critique, not a diagnosis of vendor internals. The economic target is useful task-conditioned evidence per unit of computation, rather than maximal history ingestion. Retrieval, indexing and verification introduce costs and possible errors; the optimum is workload-dependent. See INTERACT-RESET-EVAL-01.
