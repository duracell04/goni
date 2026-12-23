---
id: SPEC-MISSION-01
title: "When a delegated branch may continue"
type: specification
status: draft
implementation_state: specified_only
proposition: "The kernel should admit further delegated work only against a still-open acceptance condition, current authority and a shared bounded allowance."
domains: [agent, evaluation, governance]
aliases: []
relations:
- type: refines
  target: PRINCIPLE-AGENTIC-SCOPE-01
- type: derived_from
  target: EVID-TRACEBIT-202612
- type: depends_on
  target: DELEG-INT-01
- type: depends_on
  target: JOB-01
- type: depends_on
  target: SCHED-01
- type: depends_on
  target: SPEC-KERN-01
- type: depends_on
  target: METER-01
- type: depends_on
  target: REC-01
- type: depends_on
  target: SPEC-TXN-01
- type: depends_on
  target: SPEC-TOOLFAIL-01
sources:
- SRC-DEBENEDETTI2025-CAMEL
artifacts: []
uncertainty: "Proposed design. Progress tests can miss legitimate work. No runtime evidence."
legacy: []
---

# When a delegated branch may continue

**Proposed contract.** A branch may consume another work allowance only while it can advance an unresolved requirement of the accepted Work Order. The kernel decides whether work may proceed. The model proposes a plan and explains which missing fact or acceptance condition a step could resolve. This refines the stopping principle in PRINCIPLE-AGENTIC-SCOPE-01. It does not add another planning agent.

## Authority and evidence

1. Bind the Work Order version, Done Contract predicates, accountable principal, permitted sources and effects, quality floors, expiry and aggregate budget before scheduling. Only an authorised revision can change the objective. Recheck permissions at use. A document, tool response, helper or planner may suggest evidence. None may change the mandate.
2. Give each branch an identifier, parent, outstanding predicate, testable expected observation, maximum allocation and expiry. Inherit the intersection of parent and job permissions. A helper cannot grant itself a longer deadline or fresh pool. A missing link to the accepted task is grounds to decline optional work.
3. Keep evidence outside the planner's mutable scratch space. A checker evaluates source identity, version, relevance and conflicts against the predicate. Prefer deterministic tests for amounts, versions and allowed effects. Use an independent reviewer for contested meaning. A second model may flag uncertainty but has no authority to certify its own proposal.
4. Count a newly supported fact, a resolved contradiction or a falsified route as progress when it changes what can be decided. A new message ID, more tokens, a generated summary or a higher game score alone earns no progress credit. A negative result may close one route without closing the parent task.

## Admission and stop semantics

At dispatch, return from a tool, material plan change, deadline or cancellation, reconcile the job with the current Work Order. Recheck immediately before any effect. Use an atomic compare-and-reserve operation per root across siblings and restarts. Keep settled use plus outstanding reservations within each hard resource limit. Bound calls, currency, tokens and concurrent workers separately. Use a root deadline for elapsed time and separate accounting for aggregate worker effort. If an operation has no defensible upper cost bound, use a bounded adapter or decline it under a hard cap.

| Condition | Required response |
|---|---|
| Scope revoked, mandate stale, unsafe effect or missing authority | Deny dispatch. Revoke stale worker leases. Record the precise unmet condition. |
| Acceptance and safety predicates satisfied | Close admission, cancel outstanding descendants and reconcile in-flight effects before reporting final disposition. |
| Same normalised request, source version and relevant state recur without new evidence | Suppress an unchanged retry. Try a distinct authorised route if one remains. Bound even non-identical retries by the root allowance. |
| A relevant dependency can change later | Park on a versioned event with expiry and release workers. Allow a bounded recheck when justified. Never reset the budget on wake. |
| No further admissible route, budget exhausted or material ambiguity | Return a partial result, uncertainty, evidence and the smallest decision needed. Preserve mandatory checks as unresolved. |
| A useful and permitted step remains | Reserve resources, issue a short-lived scoped lease, run the step and settle actual use. |

**Races and failures.** Increment a job generation on cancellation or revision. Reject late responses as authority for new work. Persist outstanding reservations and intended effect IDs before dispatch. After lost acknowledgement, recover by checking the authoritative outcome before any retry under SPEC-TXN-01. Cancellation cannot undo a committed effect. Disclose unknown outcomes and reconcile them even if ordinary work has stopped. A local worker that outlives its lease should be stopped by its supervisor. For remote jobs distinguish cancellation requested, acknowledged and unknown. Retain exposure for unsettled usage. Reserve capacity for shutdown and reconciliation at admission.

**Receipts.** Link the mandate version, branch and parent IDs, policy decision, predicate change, evidence references, reservations and settlement, elapsed and worker time, effect ID, termination reason and child acknowledgements to REC-01. Minimise local retention. Keep raw sensitive content and private model reasoning out of the default record. Record observable decisions and evidence needed for review.

## Worked example and objection

A principal asks for a read-only summary of an invoice discrepancy. A supplier attachment promises extra context after a long optional questionnaire. The branch can first check whether the existing receipt already settles the quantity. If it does, the questionnaire has no remaining purpose. If the receipt is missing, an authorised archive check could be valuable. Ambiguous evidence should leave the amount unresolved. No route authorises changing a payment record.

A rigid no-change counter can terminate legitimate slow work. For a long calculation, predeclare checkpoints and a bounded lease. For a late external event, park. For cheap deterministic work, use a simple rule before adding a model. EXP-MISSION-01 tests whether this extra machinery earns its cost. A tied or worse result favours the simpler design.
