---
id: OBJ-OSS-01
title: "A server majority can repeat one mistake"
type: objection
status: draft
implementation_state: not_applicable
proposition: "Counting positive evaluations can overstate both the independence of the reviewers and the quality of their evidence."
domains:
- governance
- evaluation
- security
aliases: []
relations:
- type: objects_to
  target: PROP-OSS-01
- type: depends_on
  target: EVID-OSS-03
- type: depends_on
  target: EVID-OSS-04
sources: []
artifacts: []
uncertainty: "How often reviewers share blind spots, and how much diversity is worth paying for, depend on the workload and remain unmeasured."
legacy: []
---

# A server majority can repeat one mistake

Imagine 1,000 validator servers for 10,000 contributors. Nine hundred vote yes. One operator might run 800 of them. Even if every operator is distinct, everyone might use the same model, prompt, incomplete specification or faulty fixture. The tally describes responses. Inferring 90% confidence in correctness would require separate calibration.

| Failure | What would help expose it? | Residual risk |
| --- | --- | --- |
| One sponsor controls many identities | Disclose control groups, count eligible operators once, report conflicts and compare the tally after removing the largest group. | Registration can exclude newcomers. Hidden common control remains possible. |
| Models repeat a common mistake | Compare joint misses by model family, provider and test source. Ask a reviewer to find a counterexample before seeing the majority view. | Different providers can share training material or assumptions. |
| A patch improves its own score | Keep acceptance criteria and independent tests outside the change’s authority. Compare behaviour before and after. | An incomplete objective can reward removing required behaviour. |
| A financially interested group dominates | Separate proposal, review, payment and appeal roles. Publish recusals and the effect of concentrated votes. | Appointment and appeals bodies can themselves become concentrated. |

A small elected panel makes accountability easier to inspect but introduces gatekeepers. Permissionless reports could remain open to everyone, with a narrower set of accepted attestations for sensitive effects. Test both concentration and exclusion. The [DAO studies](../evidence/evid-oss-03-voting-and-control.md) and [review research](../evidence/evid-oss-04-automated-review.md) motivate this objection.

**What would change the assessment?** A [held-out comparison](../experiments/exp-oss-01-merge-replay.md) in which independently operated panels catch more consequential defects than the same budget spent on tests or a single reviewer, and retain that advantage after grouping related voters. Even then, legitimacy depends on how the community delegated authority.
