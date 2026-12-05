---
id: "EVID-CRYPTO-BITCOIN-MIGRATION-20261205"
title: "Bitcoin's proposed cryptographic migration paths"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "BIP 360 and BIP 361 document draft mechanisms for mitigating exposed-key risk and coordinating a legacy-signature transition."
domains: ["research","blockchain"]
aliases: []
relations: [{"type":"supports","target":"THESIS-CRYPTO-ADAPTIVE-RESILIENCE-20261205"}]
sources: ["SRC-BIP-360-P2MR","SRC-BIP-361-MIGRATION"]
artifacts: []
uncertainty: "Both are drafts. Publication establishes neither activation nor adoption; BIP 360 does not introduce post-quantum signatures."
legacy: []
---

# Bitcoin's proposed cryptographic migration paths

## Reported observation

BIP 360 proposes Pay-to-Merkle-Root without Taproot's key path. BIP 361 proposes a staged legacy-signature sunset conditional on a post-quantum output type.

## Interpretation and limitations

Both are drafts. Publication establishes neither activation nor adoption; BIP 360 does not introduce post-quantum signatures.

## References

- [SRC-BIP-360-P2MR](https://bitcoin.org/bip/360/)
- [SRC-BIP-361-MIGRATION](https://bitcoin.org/bip/361/)
