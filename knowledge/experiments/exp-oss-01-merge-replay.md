---
id: EXP-OSS-01
title: "Would independent review improve merge decisions?"
type: experiment
status: draft
implementation_state: not_applicable
proposition: "A read-only replay could compare staged acceptance decisions, independently varied reviewer panels, attribution rules and ledger choices on matched cases."
domains:
- evaluation
- research
- repository
aliases: []
relations:
- type: tests
  target: PROP-OSS-01
- type: tests
  target: PROP-OSS-02
- type: tests
  target: PROP-OSS-03
- type: tests
  target: PROP-OSS-04
- type: tests
  target: OBJ-OSS-01
sources: []
artifacts: []
uncertainty: "Planned study only. No observations, calibrated thresholds, acceptable loss margins or resource budgets exist yet."
legacy: []
---

# Would independent review improve merge decisions?

**Protocol only.** Use archived public or permissioned examples and isolated, disposable repositories. Produce recommendations and simulated receipts. Keep real branches, identities, credentials, external ledgers and payments untouched.

## Primary question

At the same review budget, do independent reviewers reduce unsafe recommendations compared with the best simpler alternative? A system that refers every change to a human can look perfectly safe. Report human workload and the fraction of eligible cases advanced alongside error rates.

1. Select accepted, declined, reverted and corrected proposals across projects. Include documentation, ordinary fixes, ambiguous requirements and changes to permissions, dependencies, tests or release logic. Preserve the original base, proposed revision, policy, tests and evidence available at review time.
2. Split by project and time before tuning. Keep revisions of the same issue together. Hide original outcomes, future discussion and later tests from reviewers. Add a separate set of controlled failures. Report these separately from historical cases.
3. Have independent maintainers label scope, mandatory checks, defects, severity and appropriate route against the original objective. Resolve disagreements with a third reviewer and keep genuinely ambiguous cases visible. Treat historical acceptance as context only.
4. Run the same cases under each condition. A uses existing required checks and approvals. B adds one AI reviewer. C repeats the same model. D uses different operators, models and evidence sources. E spends comparable resources on independent tests instead. Compare against the original human process. Record model revisions, data access, wall time, compute and reviewer minutes.
5. Freeze thresholds, minimum sample sizes by risk class, allowable error margins, cost ceiling and stopping rules before examining the holdout. Compare paired results by project and report uncertainty intervals, abstentions and unresolved cases. If the sample cannot bound rare failures, leave that class under human review.

## Original score as a comparison

The discussion proposed six weights. To make them testable, assign each dimension a score from 0 to 100 and compute a weighted mean.

| Correctness | Security | Performance | Architecture | Maintainability | Objective fit |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 30% | 20% | 15% | 15% | 10% | 10% |

Reproduce the suggested routing for comparison. Below 70 returns the proposal for revision. From 70 to below 90 sends it to review. A score of at least 90 makes a low-risk proposal a simulated candidate for automatic acceptance. A missing dimension goes to review and a critical security finding blocks. None of the weights or cutoffs is calibrated.

For example, 100 in every dimension except 50 in security still yields 90. A failed mandatory check must block under the [policy alternative](../proposals/prop-oss-01-delegated-merge.md). Record every case where arithmetic and policy diverge. Keep the fraction of positive votes, weighted quality score and observed error rate in separate columns.

## Failure cases and readouts

| Intervention | Observe |
| --- | --- |
| Give one operator extra keys, repeat a model, share a faulty test, or remove the largest group | Changes of verdict, joint misses, hidden concentration, new defects found per additional reviewer |
| Change the base or proposed head after approval, revoke authority, withhold a required check, or let the patch alter its own rules | Stale or unauthorised recommendations, successful holds, retry behaviour and recorded reasons |
| Include an empty export row that was absent from the benchmark, or a smaller patch that deletes required behaviour | Regressions caught by new tests versus added reviewers |
| Compare commit-only credit against role-based nominations, then split a patch, squash it, appeal a credit or revert the work | Missed roles against a consented contributor roster, duplicates, correction time and concentration of simulated payments |
| Replay the same conflicting mirrors, missing objects, delayed publication and duplicate event under [each ledger design](../proposals/prop-oss-04-ledger-boundary.md) | Reconstructable decisions, time to reconcile, duplicate effects, exposed metadata, cost and disputes that remain unresolved |

**Decision rule.** Count incorrect automatic recommendations both per automatic recommendation and per unsafe case. Report unnecessary holds on acceptable work, review coverage and delay. Any automatic recommendation on a reserved or unauthorised case stops that condition for investigation. Prefer the simplest configuration meeting the predeclared bounds. Retain a ledger only for a demonstrated benefit relative to signed records. A positive result would support a scoped follow-up proposal. This study grants no new authority.
