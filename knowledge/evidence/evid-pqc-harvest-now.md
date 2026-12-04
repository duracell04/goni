---
id: EVID-PQC-HARVEST-NOW
title: Harvest now, decrypt later and the confidentiality lifetime
type: evidence
status: draft
implementation_state: not_applicable
proposition: A recording made under quantum-vulnerable public-key protection can remain exposed to eventual decryption for as long as the recorded information still requires confidentiality.
domains:
- research
- cryptography
- privacy
aliases: []
relations: []
sources:
- SRC-NIST-PQC-PRIMER
- SRC-NIST-IR-8547
- SRC-NSA-PQC-2026
- SRC-NIST-FIPS-203
- SRC-NIST-FIPS-204
artifacts: []
uncertainty: Actual future recoverability depends on the protection of the captured material, attacker capabilities, and whether the data remain sensitive at the time of recovery.
legacy: []
---

# Harvest now, decrypt later and the confidentiality lifetime

An adversary can collect encrypted traffic or a protected export today and retain the bytes. If the captured material depends on a public-key mechanism a future machine can defeat, the adversary may recover the shared or wrapped key and use it to decrypt the payload later. Even when the payload uses fast symmetric encryption, the way the symmetric key was established or wrapped can matter. A future upgrade changes the protection applied to later transfers and to copies still under the owner’s control. A captured recording retains the protection it had when captured.

Consider a hospital sending a medical record across a network today. If the transport’s key agreement becomes breakable while the contents are still sensitive, the captured session can matter decades after transfer. For a design review, record three time horizons for each data flow. How long the data must remain confidential, how long migration will take, and how soon a relevant attacker capability could plausibly arrive. Exposure accumulates during the migration, with earlier priority for long-lived secrets that can be collected now.

The mechanism explains why the December assessment and the migration recommendation can coexist. The assessment describes current publicly stated risk. The recommendation addresses exposure that can begin at capture and last beyond the migration. Signature migration has a separate integrity and authenticity rationale, including long-lived firmware and signed records.
