---
id: EVID-OSS-02
title: "What a Git policy or blockchain record can establish"
type: evidence
status: draft
implementation_state: not_applicable
proposition: "Published systems offer ways to inspect repository policy, software production steps or shared records without settling the engineering merit of a patch."
domains:
- research
- repository
- security
- governance
aliases: []
relations:
- type: supports
  target: PROP-OSS-04
- type: supports
  target: PROP-OSS-01
sources:
- SRC-YELGUNDHALLI2025-GITTUF
- SRC-TORRESARIAS2019-INTOTO
- SRC-KOKILA2025-GIT
- SRC-ALIMOGLU2026-SOFTWARE-ORG
- SRC-CASTRO1999-PBFT
artifacts: []
uncertainty: "The systems have different workloads and trust assumptions. Their performance figures cannot be compared directly or transferred to Goni."
legacy: []
---

# What a Git policy or blockchain record can establish

## Two ways to examine the same merge

A reviewer asks whether an authorised operator approved revision H under policy P. A second reviewer asks whether an independently run build used H. These questions have different evidence requirements.

| Academic source | Reported contribution | Relevance and limit |
| --- | --- | --- |
| [Yelgundhalli et al., NDSS 2025](https://www.ndss-symposium.org/ndss-paper/rethinking-trust-in-forge-based-git-security/) | **gittuf** distributes policy management and records Git reference activity so repository users can check authorisation independently of a hosting service. The paper evaluates Git and Kubernetes histories. | A strong baseline for reconstructing who could update a branch. A permitted change can still contain a defect. |
| [Torres-Arias et al., USENIX Security 2019](https://www.usenix.org/conference/usenixsecurity19/presentation/torres-arias) | **in-toto** connects authorised supply-chain steps with signed records of inputs and outputs. The authors examine 30 historical compromises. | Useful for binding a check to what was actually built. The project still selects tests and trusts the designated actors. |
| [Kokila et al., ICRDICCT 2025](https://doi.org/10.5220/0013869800004919) | The authors describe Git and CI/CD integration with smart-contract checks and IPFS-backed storage. | Direct precedent for a hybrid version-control architecture. Its evaluation does not establish an advantage for an AI merge panel. |
| [Alimoglu & Ozturan, 2026](https://doi.org/10.1016/j.bcra.2026.100493) | **AutonomousSoftwareOrg** combines software funding, votes, citations and execution history. The authors report deploying and testing a contract on Bloxberg. | A close organisational precedent. Reconstructing an execution graph leaves open whether a proposed change deserves acceptance. |
| [Castro & Liskov, OSDI 1999](https://www.usenix.org/conference/osdi-99/practical-byzantine-fault-tolerance) | Practical Byzantine fault tolerance addresses state-machine replication under a stated fault model. | Replicas can agree on the order of recorded votes even when the reviewers misjudge a patch. A replication quorum supplies no measured accuracy for an AI reviewer. |

## Interpretation for Goni

The first comparison for [the ledger proposal](../proposals/prop-oss-04-ledger-boundary.md) is a signed, independently checkable Git history with build records. An additional ledger earns its place if independent organisations need a common record of ordering or settlement and the simpler arrangement leaves a demonstrated dispute unresolved. No comparison ran here.
