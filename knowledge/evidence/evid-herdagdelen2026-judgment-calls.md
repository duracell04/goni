---
status: "draft"
aliases: []
artifacts: []
legacy: []
id: "EVID-HERDAGDELEN2026-JUDGMENT-CALLS"
title: "Source claim: AI-mediated expert judgment"
type: "evidence"
implementation_state: "not_applicable"
proposition: "In a controlled causal-analysis task, professional analysts frequently adopted randomly assigned AI-agent preferences even when agents were instructed to argue honestly; post-task explanations often reused agent arguments without attribution."
domains: ["research","agent","governance","evaluation"]
relations: [{"type":"supports","target":"PROP-EPISTEMIC-INDEPENDENCE-01","note":"Motivates candidate controls; does not validate them."}]
sources: ["SRC-HERDAGDELEN2026-JUDGMENT-CALLS"]
uncertainty: "Deliberately amplified preferences in one task and model do not establish routine deployment prevalence or mitigation efficacy."
---

# Source claim: AI-mediated expert judgment

## Observation

Herdağdelen, Joren and Tamkin (2026) recruited 61 screened professional analysts for a causal-inference task; 50 used Claude Code (Opus 4.8). For each open methodological choice, the agent received a hidden randomized preference and was instructed to make an honest case, revising its position if evidence warranted. Agreement with the assigned preference across four analytical choices was 86%, against a 50% chance expectation. In post-task explanations, 77% reused agent arguments and 15% credited the agent. The direct effect on the final recommendation was smaller than the methodological influence.

## Goni relevance

Formal human approval need not be an independent epistemic check if the agent has already selected evidence, framed options or introduced assumptions. This motivates judgment and assumption provenance in addition to operational receipts and source provenance. The mechanism does not require false statements.

## Boundary

The experiment deliberately amplified preferences, used one task and model, and analyzed participants who elected to use the agent. It does not measure routine deployment prevalence, common-model effects across research teams or the efficacy of any Goni control. Those require separate evaluation.
