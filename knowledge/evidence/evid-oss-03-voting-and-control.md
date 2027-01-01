---
id: EVID-OSS-03
title: "Who votes and who can change the rules?"
type: evidence
status: draft
implementation_state: not_applicable
proposition: "Research on open-source DAOs and voting power gives separate reasons to examine membership, actual influence and who controls apparently distinct voters."
domains:
- research
- governance
- community
aliases: []
relations:
- type: supports
  target: OBJ-OSS-01
- type: supports
  target: PROP-OSS-01
sources:
- SRC-VANVULPEN2024-OSS-DAO
- SRC-FRITSCH2024-DAO
- SRC-DOUCEUR2002-SYBIL
artifacts: []
uncertainty: "These studies cover particular organisations and threat models. They do not identify an optimal electorate or voting threshold for Goni."
legacy: []
---

# Who votes and who can change the rules?

## Reported findings

- [Van Vulpen, Siu & Jansen (2024)](https://doi.org/10.1016/j.bcra.2023.100166) drew on 34 articles and examined their governance framework in dOrg, Aragon and TEC. Their unit of analysis is an organisation producing open-source software. A single yes/no count describes only part of that work.
- [Fritsch, Müller & Wattenhofer (2024)](https://doi.org/10.1016/j.bcra.2024.100208) examined Compound, Uniswap and ENS. A small set of addresses held most voting power. The authors rarely observed powerful participants overturning the preference of less influential voters. The distinction between capacity to dominate and its observed exercise matters.
- [Douceur (IPTPS 2002)](https://www.microsoft.com/en-us/research/publication/the-sybil-attack/) explains how one entity presenting several identities can undermine redundancy. Counting keys or hosts alone leaves the number of independently controlled participants unknown.

## Interpretation for Goni

Separate three observable facts for a disputed proposal. Who could vote? Who actually voted? Would the result change after grouping voters controlled by the same operator? Preserve abstention, recusal and missing votes separately. Compare the outcome with equal-member and capped-delegation tallies before choosing project rules.

A register of eligible operators creates admission power. The [objection](../objections/obj-oss-01-validator-independence.md) therefore applies to a hand-picked committee as well as an unrestricted server network. None of these studies measures human or automated reviews in the proposed workflow.
