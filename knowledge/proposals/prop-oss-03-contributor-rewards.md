---
id: PROP-OSS-03
title: "Rewarding durable work across the project"
type: proposal
status: draft
implementation_state: specified_only
proposition: "A sponsor could fund several categories of contribution and reassess their usefulness before assigning rewards, independently of the merge decision."
domains:
- community
- governance
- billing
aliases: []
relations:
- type: depends_on
  target: PROP-OSS-02
- type: refines
  target: PRINCIPLE-AGENTIC-SCOPE-01
sources: []
artifacts: []
uncertainty: "The example is a thought experiment. Funding, weights, attribution windows and appeal rules remain undecided."
legacy: []
---

# Rewarding durable work across the project

## The incentive problem

A developer who removes 10,000 redundant lines may do more for a project than one who adds 10,000. Someone who removes a difficult feature can also make every benchmark look better. Compare the result with the accepted behaviour and retained tests, and examine maintenance burden after a release. The [evidence on incentives](../evidence/evid-oss-05-credit-and-incentives.md) motivates testing these trade-offs.

## Original sponsor illustration

The design discussion used a hypothetical annual CHF 1,000,000 pool. These amounts describe a scenario. Goni has made no allocation or funding commitment.

| Purpose | Share | Illustrative CHF |
| --- | ---: | ---: |
| Development | 50% | 500,000 |
| Security | 15% | 150,000 |
| Maintenance | 15% | 150,000 |
| Independent validation | 10% | 100,000 |
| Documentation | 5% | 50,000 |
| Treasury | 5% | 50,000 |
| **Total** | **100%** | **1,000,000** |

## Alternative to a payment for every merge

Group related revisions under an accepted outcome. Record co-contributors, independent review, useful objections and follow-up support. Reward reviewers for reproducible work regardless of their verdict. Recuse beneficiaries from allocating their own rewards. Reassess agreed criteria after a declared interval using regressions, continued use, downstream maintenance and documented reversions. Give low-visibility maintenance its own review path.

Compare allocations with flat bounties and simple activity counts. Inspect patch splitting, mutual endorsements, over-rewarding highly visible features, late defects and the share reaching people without write access. A sponsor could choose ordinary grants or separately authorised settlement. The [planned comparison](../experiments/exp-oss-01-merge-replay.md) uses simulated amounts only.
