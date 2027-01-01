---
id: EVID-OSS-05
title: "Who gets credit when a change lands?"
type: evidence
status: draft
implementation_state: not_applicable
proposition: "Studies of contributor acknowledgement and issue bounties give distinct reasons to evaluate visible credit and the effect of incentives separately."
domains:
- research
- community
- governance
aliases: []
relations:
- type: supports
  target: PROP-OSS-02
- type: supports
  target: PROP-OSS-03
sources:
- SRC-YOUNG2021-ATTRIBUTION
- SRC-ZHOU2019-BOUNTIES
- SRC-HOLMSTROM-MILGROM1991-MULTITASK
artifacts: []
uncertainty: "Recorded acknowledgement is selective and the bounty analysis is observational. Neither supplies a conversion rate from activity to money."
legacy: []
---

# Who gets credit when a change lands?

## Research and its limits

[Young et al., MSR 2021](https://doi.org/10.1109/MSR52588.2021.00036) compared community-maintained All Contributors records with GitHub activity and top-committer indicators. Explicit recognition surfaced work such as finding bugs and developing ideas. Projects that adopt a recognition system may differ from projects that do not. A list can still miss people.

[Zhou et al., 2019 preprint](https://arxiv.org/abs/1904.02724) studied 5,445 Bountysource bounties on GitHub projects. Earlier posting and established project use of bounties were associated with issues being addressed. The relative importance of the amount varied with project history. These are associations. They do not show that a larger payment caused a better fix.

[Holmström & Milgrom (1991)](https://doi.org/10.1093/jleo/7.special_issue.24) model incentives across multiple tasks. A strong incentive for easily measured output can divert effort from work that is hard to measure. This is an economic analogy to rewarding commits, with no estimate for an open-source community.

## Interpretation for Goni

A reporter, test author, patch author and reviewer may all have contributed to one correction. The [credential proposal](../proposals/prop-oss-02-contribution-credentials.md) preserves those roles. The [reward proposal](../proposals/prop-oss-03-contributor-rewards.md) asks separately whether a sponsor can recognise maintenance and follow-up work without creating incentives to fragment patches. The [evaluation](../experiments/exp-oss-01-merge-replay.md) measures omitted contributors and reward concentration independently of merge quality.
