---
id: EVID-OSS-01
title: "Who controls main? A comparison of existing projects"
type: evidence
status: draft
implementation_state: not_applicable
proposition: "Existing systems cover different stages of a contribution, from signing and review to choosing a branch or recognising work."
domains:
- repository
- community
- governance
- research
aliases: []
relations:
- type: supports
  target: PROP-OSS-01
- type: supports
  target: PROP-OSS-02
- type: supports
  target: PROP-OSS-04
sources:
- SRC-GIT-COMMIT-IDENTITY
- SRC-GIT-VERIFY-COMMIT
- SRC-GITHUB-AUTOMERGE
- SRC-RADICLE-CANONICAL
- SRC-GITOPIA-DAO
- SRC-GITOPIA-PR
- SRC-GOSH-SMV
- SRC-GITCONSENSUS-VOTES
- SRC-GITPOAP-OVERVIEW
- SRC-GITPOAP-BOT
- SRC-ERC5192-LOCK
- SRC-TAUCETI-REVIEW
artifacts: []
uncertainty: "First-party descriptions, including two pinned READMEs, establish design precedents only. No availability, security, adoption or completeness audit was performed."
legacy: []
---

# Who controls main? A comparison of existing projects

## Reading the comparison

This targeted review covers the systems raised in the design discussion and two baselines. It uses first-party documentation available by 1 January 2027. Repository links fix a documentation revision where available. Service pages can change. The [academic analysis](../evidence/evid-oss-02-git-and-ledger-research.md) treats research results separately.

| System | Documented mechanism | Question left for Goni |
| --- | --- | --- |
| [Git metadata](https://git-scm.com/docs/git-commit) and [signed commits](https://git-scm.com/docs/git-verify-commit) | Author and committer fields can differ. A signature covers the commit under a key. | Who commissioned the work, contributed ideas, controlled the key or authorised this operation? |
| [GitHub auto-merge](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request) | A repository can merge a pull request once required reviews and checks pass. | What assurance would an external verifier add to this baseline? |
| [Radicle](https://radicle.dev/guides/protocol) | Peers derive a canonical default branch from delegates’ signed references. The guide illustrates two of three delegates publishing the same commit. | How are delegates chosen, removed and distinguished from technical reviewers? |
| [Gitopia governance](https://docs.gitopia.com/dao-tutorial/index.html) and [merge flow](https://docs.gitopia.com/pull-request/index.html) | A DAO can require weighted approval to merge. The Git server documentation describes broadcasting the transaction after a successful merge. | What happens when Git changes and the broadcast fails? |
| [GOSH](https://docs.gosh.sh/on-chain-architecture/organizations-gosh-dao-and-smv/) | A DAO can lock branches and use soft-majority votes on proposals. | Which changes warrant a community decision? |
| [GitConsensus](https://www.gitconsensus.com/) | A repository configures voting rules. Reactions on a pull request can drive merge or closure. | Can an eligible voter approve only the exact revision reviewed? |
| [GitPOAP overview](https://docs.gitpoap.io/) and [bot README](https://github.com/gitpoap/gitpoap-bot/blob/d4036d275cd3943cc470fab6867bd444a900f173/README.md) | Qualifying merged pull requests and maintainer nominations can earn contributor recognition. | How can a contributor contest attribution or keep their identity private? |
| [ERC-5192](https://eips.ethereum.org/EIPS/eip-5192) | An ERC-721 token signals a locked state during which transfers must fail. | Who issues a credential, keeps it locked, corrects it or handles a lost key? |
| [Tau Ceti, Review and Merging](https://github.com/TauCetiProject/TauCeti/blob/a393eeb37b51ae575c0bb31ba7eb771b79fa3af4/README.md) | Humans direct a Lean mathematics roadmap. Eligible AI reviews and CI admit ordinary changes to a staging queue. Human infrastructure review stays separate. | Which results would transfer to software without a formal proof checker? |

## Interpretation

A project could start with ordinary Git and a protected branch. Radicle addresses shared recognition of the official version. Gitopia and GOSH address collective decision rights. Tau Ceti shows a concrete way to handle routine changes under a bounded rubric. These are different choices a project can evaluate independently.

The sources provide precedents for parts of the proposal. They leave the combined error rate, participation costs and value of adding a blockchain unresolved. This comparison makes no claim of market uniqueness.
