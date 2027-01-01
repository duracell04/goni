---
id: SYN-OSS-01
title: "Who gets to merge? Git, blockchain and AI review"
type: synthesis
status: draft
implementation_state: not_applicable
proposition: "Open-source projects could share control over an official Git branch while keeping technical assessment, contribution credit and payment independently reviewable."
domains:
- community
- governance
- repository
- research
aliases: []
relations:
- type: synthesizes
  target: PROP-OSS-01
- type: synthesizes
  target: PROP-OSS-02
- type: synthesizes
  target: PROP-OSS-03
- type: synthesizes
  target: PROP-OSS-04
- type: synthesizes
  target: OBJ-OSS-01
- type: synthesizes
  target: EVID-OSS-01
- type: synthesizes
  target: EVID-OSS-02
- type: synthesizes
  target: EVID-OSS-03
- type: synthesizes
  target: EVID-OSS-04
- type: synthesizes
  target: EVID-OSS-05
- type: synthesizes
  target: EXP-OSS-01
- type: derived_from
  target: GONI-THESIS-7BFB74017D50
- type: derived_from
  target: GONI-IMAP-ED288DB4EAF5
sources: []
artifacts: []
uncertainty: "Exploratory design from the 31 December 2026 discussion. No change to Goni governance, working software, evaluation result or token issuance follows from this draft."
legacy: []
---

# Who gets to merge? Git, blockchain and AI review

**The question.** Could an open-source project accept work from people and AI agents, recognise each contribution with a unique token, and let independent servers decide when an update belongs on `main`?

Consider a patch that makes an export faster. All reviewers approve. A user then discovers that the optimisation silently dropped empty rows. Who set the requirement? Who checked the example? Who authorised the merge? And who gets credit for finding the regression? Goni’s [separation of intelligence and authority](../theses/goni-thesis-7bfb74017d50-2-core-thesis-separating-intelligence-from-authority.md) makes it possible to answer each question separately.

## Follow one contribution

| Decision | Draft design | Research behind it |
| --- | --- | --- |
| What should the project accept? | [Community decisions and delegated merges](../proposals/prop-oss-01-delegated-merge.md) | [Who actually controls a vote?](../evidence/evid-oss-03-voting-and-control.md) |
| Did the change preserve the required behaviour? | [The objection to counting servers](../objections/obj-oss-01-validator-independence.md) | [Automated review and shared mistakes](../evidence/evid-oss-04-automated-review.md) |
| Which commit is official if Git and a chain disagree? | [Signed Git, a ledger witness or a ledger-governed branch](../proposals/prop-oss-04-ledger-boundary.md) | [Git policy, supply-chain records and blockchain research](../evidence/evid-oss-02-git-and-ledger-research.md) |
| Who contributed, including people absent from the commit history? | [Role-based records and optional non-transferable NFTs](../proposals/prop-oss-02-contribution-credentials.md) | [Attribution and incentive studies](../evidence/evid-oss-05-credit-and-incentives.md) |
| How could a sponsor reward lasting improvements? | [Funding scenario and alternative to per-merge payment](../proposals/prop-oss-03-contributor-rewards.md) | [Proposed replay and allocation comparison](../experiments/exp-oss-01-merge-replay.md) |

## What already exists?

The [project comparison](../evidence/evid-oss-01-existing-projects.md) covers Git, GitHub, Radicle, Gitopia, GOSH, GitConsensus, GitPOAP, ERC-5192 and Tau Ceti. The academic notes link to 13 newly catalogued works and one existing economics reference. They distinguish published findings from Goni’s interpretation. The closest research precedents combine parts of the idea. Whether the combination earns its extra cost remains an empirical question.

A useful first trial is the [read-only replay](../experiments/exp-oss-01-merge-replay.md). Compare spending the next unit of effort on another model, an independently written test or a maintainer’s attention. Separately ask which dispute a shared ledger resolves that signed Git records leave open.

## Origin and scope

The 31 December 2026 design discussion proposed a Git and blockchain hybrid, individual contribution tokens, distributed assessment and automatic integration. The numerical weights, thresholds and sponsor pool were illustrative examples from the discussion. The alternative designs, objections and literature review were prepared for the blueprint on 1 January 2027. [Current repository governance](../../GOVERNANCE.md) remains in force.
