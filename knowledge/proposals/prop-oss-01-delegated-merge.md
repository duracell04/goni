---
id: PROP-OSS-01
title: "Delegating an exact update to main"
type: proposal
status: draft
implementation_state: specified_only
proposition: "An open-source community could delegate a narrow class of merges to a policy-controlled executor while retaining authority over objectives, high-impact changes and the rules themselves."
domains:
- governance
- agent
- policy
- repository
aliases: []
relations:
- type: refines
  target: GONI-THESIS-7BFB74017D50
- type: refines
  target: GONI-SPEC-EDCF41FBC03B
- type: depends_on
  target: DELEG-INT-01
- type: depends_on
  target: SPEC-POL-01
- type: depends_on
  target: TOOL-01
- type: depends_on
  target: REC-01
sources: []
artifacts: []
uncertainty: "This is a candidate project policy. Membership criteria, thresholds and eligible paths need project approval and empirical evaluation."
legacy: []
---

# Delegating an exact update to main

## Who decides?

The founding question is whether independently operated servers could judge a contribution and advance the community’s chosen branch automatically. Consider a project in which contributors elect maintainers and approve a versioned charter. The charter defines the electorate, an appeal route, validator appointments, revocation and what can be delegated. Record the eligible membership snapshot, voting rule, quorum, recusals, expiry and tally for each charter decision.

For example, a community might vote on whether preserving empty rows is a compatibility requirement. Review servers supply signed observations. Human members can vote on direction and exceptional changes. The executor gets a narrowly scoped permission to update one repository reference. These roles have separate credentials. Opening an account, earning a badge or operating more machines confers no extra votes. Changes to the charter, eligibility list, tests that govern acceptance or executor permissions require separate human review under the existing rules.

## One proposed change

1. **Propose.** A human or authorised agent links a signed revision to a named objective and acceptance criteria. Record the sponsoring principal separately from the tool that prepared it.
2. **Freeze the candidate.** Bind repository identity, target ref, current base B, proposed head H, exact integration commit M, policy version, check definitions and expiry into one review request. Prepare M in isolation. Reviewers sign results for that request.
3. **Gather evidence.** Independent operators build and test M in isolated environments without branch credentials. Record check inputs, results, runner and model versions, confidence limits and dissent. Treat patch text as untrusted input. AI may flag risks and suggest tests.
4. **Apply the current policy.** Deterministic checks evaluate scope, permissions, required results and operator independence. An illustrative low-risk class is a spelling correction within approved prose paths that leaves links, code examples and generated output contracts unchanged.
5. **Act once.** A scoped executor rechecks permission, revocation, expiry and the exact candidate immediately before the update. It conditionally advances the ref from B to M only while B remains current. Where the host cannot enforce that condition, use human review. A new base, head, policy or check definition requires fresh evaluation.
6. **Observe and record.** Read the resulting reference and its history. Record outcome, evidence references, dissent and decision basis in a [Goni receipt](../specifications/rec-01-receipts-rec-01.md). If the outcome is uncertain, reconcile before retrying or issuing credit. A later revert has its own decision and linked receipt.

## Routes in priority order

| Condition | Proposed result |
| --- | --- |
| Invalid authority, a failed mandatory check or an unresolved critical security finding | Block this candidate and record the reason. |
| Changed base, contents or policy | Invalidate the stale decision and recompute against the new inputs. |
| Policy, release, permissions, security-sensitive or other reserved change | Escalate to authorised humans. A proposal cannot approve its own change of rules. |
| Missing quorum, uncertain scope, conflicting evidence, material reviewer objection or missing precondition | Hold for review. A timeout records an abstention. |
| Explicitly delegated low-risk scope, complete passing checks and required independent approvals | Eligible for the conditional branch update. The [experiment](../experiments/exp-oss-01-merge-replay.md) simulates this decision only. |

Anyone may contest a decision with a reproducible example. A designated reviewer outside the original panel can pause automatic handling for the affected scope and record a reasoned disposition. A release, deployment, credential issue and transfer of funds each require their own authority.

For comparison, the [original numerical scoring idea](../experiments/exp-oss-01-merge-replay.md) remains an experimental alternative. The [case against counting servers](../objections/obj-oss-01-validator-independence.md) explains the limits of a majority.
