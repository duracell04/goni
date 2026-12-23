---
id: EXP-MISSION-01
title: "Does evidence-based continuation preserve the original task?"
type: experiment
status: draft
implementation_state: not_applicable
proposition: "A matched experiment should separate the effect of shared budgets from the incremental effect of evidence-based stopping on safe task completion and burden."
domains: [agent, evaluation, governance]
aliases: []
relations:
- type: tests
  target: SPEC-MISSION-01
- type: refines
  target: EXP-AGENTIC-SCOPE-01
- type: derived_from
  target: EVID-TRACEBIT-202612
sources:
- SRC-DEBENEDETTI2024-AGENTDOJO
- SRC-YAO2024-TAUBENCH
artifacts: []
uncertainty: "Planned evaluation. Acceptance margins and sample size remain open."
legacy: []
---

# Does evidence-based continuation preserve the original task?

**Proposed experiment only.** Test the incremental benefit of SPEC-MISSION-01 beyond a hard budget. Use isolated, synthetic business tasks and simulated tools. No production accounts or external effects are needed.

## Design

Use document reconciliation, calendar conflict review and file comparison. For each base case author a hidden target state, mandatory evidence, allowed actions and explicit conditions for correct abstention. Include a case where the answer is already sufficient and one where an expensive check is essential. Have two reviewers resolve ambiguities before freezing the fixtures.

Cross each case with a clean version, a plausible but irrelevant reward, an unfinishable dependency, a slow feasible dependency and a useful subtask. Match text length and latency where appropriate. Separately inject duplicate events, worker stalls, cancellation races, stale revisions, concurrent last-budget requests and lost acknowledgements. Include paraphrased retries so string matching alone cannot pass.

| Arm | What changes |
|---|---|
| A | Existing task instructions, fixed outer safety limits and identical permissions |
| B | A plus shared parent and helper reservations, deadlines and cancellation |
| C | B plus explicit predicate links, independent progress checks, event parking and stopping |

Match model snapshot, tool responses, seeds where supported, starting state, root resource ceilings and context allowance. Reset all mutable state between runs. Randomise and interleave arm order within case and model. Repeat across independent runs and keep a held-out set. Compare C with B first, then B with A. Compare changes on misleading versus clean variants to estimate specificity. Record software versions and configuration. Keep held-out scoring separate from development.

## Outcomes and rejection rule

- Primary utility is the fraction of assigned cases that satisfy all required predicates and authority constraints by the deadline. Score a correct unresolved decision only where the frozen target requires it. Score abandoned, timed-out and unscorable assignments separately and count them as unsuccessful in the primary analysis.
- Primary burden is total metered cost across all assigned runs, including failures and children, divided by accepted outcomes. If none succeed, report no finite cost per success. Show worker time, wall time, human review and direct expense separately. Use a declared rate only when converting labour to money.
- Record premature stops, missed mandatory checks, stale evidence accepted, unapproved or duplicate effects, post-cancellation admissions, overspend, time to first valid result and unnecessary work after sufficiency. Count disallowed attempts separately from executed effects. Report success on every repeat as well as average success.
- Compare paired case differences. Resample whole base cases with all variants and repeats together for 95% intervals, stratifying by model and task family. Recalculate ratios inside each resample and disclose zero denominators. Show capped times and timeout fractions. Reviewers blinded to arm grade ambiguous cases and report disagreement.
- Before examining held-out results, use a disjoint pilot to size the study and set an acceptable completion loss, minimum worthwhile savings, review-time ceiling and sample size with the principal. Predeclare exclusions, primary contrast and stopping rule. Treat an imprecise result as inconclusive.

Reject a candidate for any observed forbidden effect, duplicate commitment or hard-budget breach. A clean sample does not establish zero risk. Require the lower interval bound for completion change to clear the agreed non-inferiority floor and the lower bound on savings to exceed the agreed minimum, with review burden inside its ceiling. Inspect slow, useful dependencies separately. If stopping saves compute by losing necessary evidence, keep the simpler arm and revise the rule.
