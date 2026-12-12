---
id: "EVID-WU2025-LONGMEMEVAL"
title: "Source claim: LongMemEval"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "LongMemEval reports substantial long-term memory accuracy degradation in evaluated chat assistants and long-context models, motivating task-specific memory evaluation."
domains: ["research","memory"]
aliases: []
relations: [{"type":"supports","target":"INTERACT-RESET-EVAL-01"}]
sources: ["SRC-WU2025-LONGMEMEVAL"]
artifacts: []
uncertainty: "Published benchmark results depend on evaluated systems and tasks; not GONI or current-product validation."
legacy: []
---

# Source claim: LongMemEval

Wu et al. (ICLR 2025) introduce 500 questions spanning information extraction, multi-session reasoning, temporal reasoning, knowledge updates and abstention in scalable histories. They report approximately 30% accuracy degradation on sustained-interaction memory tasks for evaluated commercial assistants and long-context models. Index granularity, augmented indexing keys and time-aware query expansion are investigated as improvements.

GONI interpretation: evaluate retrieval, reading and state updates separately; transcript persistence alone does not imply recall. The paper does not test the proposed rollover contract, exact authority invariants or indefinite correctness.
