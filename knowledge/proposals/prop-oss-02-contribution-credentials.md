---
id: PROP-OSS-02
title: "A contribution credential for each recognised role"
type: proposal
status: draft
implementation_state: specified_only
proposition: "A project could issue a unique, correctable record for each recognised contributor role, with an optional non-transferable NFT as a public representation."
domains:
- community
- governance
- repository
aliases: []
relations:
- type: refines
  target: REC-01
- type: depends_on
  target: GONI-SPEC-67C20FD1E8A7
sources:
- SRC-ERC5192-LOCK
artifacts: []
uncertainty: "Attribution disputes, key recovery, joint work and public linkability remain governance questions. A credential represents a project assertion."
legacy: []
---

# A contribution credential for each recognised role

## A fix has several contributors

An export drops empty rows. One person reports it, another writes the failing example, a maintainer delegates the repair to an agent and a reviewer checks compatibility. A squash merge might show a single commit. The project could recognise four roles against one accepted result, recording the agent and sponsoring principal separately. A useful report, review or design can also receive recognition by a separate acceptance decision even when the patch is declined.

| Record | Proposed contents |
| --- | --- |
| Subject and issuer | Project identity, recipient-selected identifier, role, issuer and basis for connecting the signer to the contributor |
| Accepted work | Stable contribution ID, original revisions or issue, landed revision if applicable, objective, acceptance receipt and dated evidence |
| Delegation | Responsible principal, agent or tool identity where relevant, scope and references to co-contributors |
| Lifecycle | Unique award ID, issue time, current standing, any superseding record and dispute outcome |

Use the project, acceptance event, recipient and role as a duplicate check. Preserve original revisions across rebase or squash. A signed commit establishes that a key signed particular content. A project still needs evidence for claims about who devised, wrote, tested or reviewed it. See [the attribution research](../evidence/evid-oss-05-credit-and-incentives.md).

## Representation and correction

Start with a signed record that the recipient can keep locally. A recipient could opt into an individually identifiable, locked NFT for portable public recognition. [ERC-5192](https://eips.ethereum.org/EIPS/eip-5192) exposes a lock state. Permanent transfer restrictions would require an issuer policy that keeps it locked. A locked wallet token cannot establish who controls the wallet.

A contributor can challenge an omission or misattribution. A separate reviewer records the ruling, marks the disputed record and links any corrected or reissued credential. Key recovery retires the prior credential before replacement. A reverted fix remains part of history, with the later outcome visible. Public links between wallets and projects may persist even after correction. Keep personal evidence private and publish only with permission.

A credential can inform a project-specific track record. The project treats legal rights, [compensation](../proposals/prop-oss-03-contributor-rewards.md), reputation and [authority to merge](../proposals/prop-oss-01-delegated-merge.md) as separate decisions.
