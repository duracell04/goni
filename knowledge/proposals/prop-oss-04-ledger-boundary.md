---
id: PROP-OSS-04
title: "When a Git project might need a blockchain"
type: proposal
status: draft
implementation_state: specified_only
proposition: "A shared ledger could anchor selected decisions across organisations once signed Git history and independent receipts leave a specific ordering or settlement dispute unresolved."
domains:
- governance
- repository
- network
- security
aliases: []
relations:
- type: refines
  target: GONI-IMAP-A1A90A190EB2
- type: refines
  target: GONI-IMAP-ED288DB4EAF5
- type: depends_on
  target: REC-01
sources: []
artifacts: []
uncertainty: "No ledger, network, finality rule or token is selected. A local record cannot guarantee external availability and a public anchor may reveal activity."
legacy: []
---

# When a Git project might need a blockchain

## Choose one authority for the official version

Git carries code and history. A community still chooses which version its users should treat as official. Consider three alternative designs for that choice.

| Design | What counts as official? | Trade-off |
| --- | --- | --- |
| A. Signed Git and policy records | A ref update accepted under the project policy, with independently inspectable approvals and build records | Lowest integration burden. Participants still need a shared way to discover the latest accepted state. |
| B. Git with a ledger witness | The same Git decision as A. An external ledger timestamps a batch commitment to past receipts. | A third party can compare later records against the commitment. Publication costs, timing leaks and outages enter the design. |
| C. Ledger-governed Git | The project recognises a finalised contract event naming the previous and next commit under a policy version. Git hosts mirror that choice. | Independent groups share an ordering rule. They must also govern the contract, choose finality conditions, recover from outages and keep the referenced Git objects available. |

For B, keep code, personal information, prompts, logs and full ballots with their authorised custodians. Use [the existing anchoring proposal](../implementation-maps/goni-imap-a1a90a190eb2-4-role-c-receipts-with-tamper-evident-anchoring.md) to commit a batch of receipts. Keep inclusion evidence and the signed originals available to authorised auditors. Even a public digest may permit linkage or guessing. A witness records what was committed, while an auditor still needs the underlying records.

## What happens if the two systems disagree?

Suppose Git updates successfully and the external service times out. Under B the change remains merged and its anchor is pending. Retry only publication after checking the batch identifier. Under C the Git host cannot declare the change official while the event is pending. A finalised event with missing Git objects is an availability failure. Mark the mirror stale, reconstruct from independent copies and hold subsequent changes until reconciled. Neither outcome triggers a second payout.

A contract would receive signed claims about off-chain checks. It cannot inspect the real test environment from a vote alone. Compare [the published systems](../evidence/evid-oss-02-git-and-ledger-research.md) and run [the same incident under all three designs](../experiments/exp-oss-01-merge-replay.md) before adding a network dependency.
