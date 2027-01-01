---
id: EVID-OSS-04
title: "The limits of agreement between automated reviewers"
type: evidence
status: draft
implementation_state: not_applicable
proposition: "Research supports testing automated review on bounded tasks while separately measuring common errors and functional regressions."
domains:
- research
- software
- evaluation
- agent
aliases: []
relations:
- type: supports
  target: OBJ-OSS-01
- type: supports
  target: EXP-OSS-01
sources:
- SRC-TANG2024-CODEAGENT
- SRC-KIM2025-CORRELATED-ERRORS
- SRC-QI2015-PATCHES
artifacts: []
uncertainty: "The studies address different systems and datasets. None estimates the probability of a bad merge under the proposed policy."
legacy: []
---

# The limits of agreement between automated reviewers

## Three different measurements

| Question | Reported observation | Limit |
| --- | --- | --- |
| Can agents divide review work? | [Tang et al., EMNLP 2024](https://doi.org/10.18653/v1/2024.emnlp-main.632) evaluate CodeAgent on commit-message consistency, introduced vulnerabilities, style and revision suggestions. A supervisory agent checks whether the discussion stays on task. | Task benchmarks leave the downstream costs of a mistaken merge open. |
| Does a second model supply independent evidence? | [Kim et al., ICML 2025](https://proceedings.mlr.press/v267/kim25e.html) study more than 350 models across two leaderboards and résumé screening. On one leaderboard, when both models were wrong, they agreed 60% of the time. Correlation persisted across providers. | The denominator consists only of cases in which both models erred on that dataset. Code review needs its own estimate. |
| Can an apparently successful repair remove useful behaviour? | [Qi et al., ISSTA 2015](https://doi.org/10.1145/2771783.2771791) re-examined GenProg, RSRepair and AE. They found evaluation mistakes and many changes equivalent to deleting functionality. | These older repair tools differ from current agents. The transferable lesson concerns independent checks of intended behaviour. |

## Interpretation for Goni

Suppose a patch speeds up an export by skipping empty rows. Every reviewer sees the same faster benchmark and green test suite. An independent fixture containing an intentionally empty row could reveal that the patch changed the file format. Ten more reviews of the same evidence might miss it.

The [proposed replay](../experiments/exp-oss-01-merge-replay.md) compares the marginal benefit of another model with that of a new test. The example above is hypothetical.
