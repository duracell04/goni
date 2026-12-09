---
{
  "id": "EVID-BATLE2025-REAL-COMPLEX",
  "title": "Source claim: Batle et al. 2025 real-complex discrimination",
  "type": "evidence",
  "status": "draft",
  "implementation_state": "not_applicable",
  "proposition": "Batle et al. report an IBM Quantum witness of 15.44, more than 100 reported standard deviations above their real-separable upper bound of approximately 14.69.",
  "domains": [
    "research",
    "system",
    "epistemology",
    "quantum-foundations"
  ],
  "aliases": [],
  "relations": [
    {
      "type": "supports",
      "target": "EVID-RENOU2021-REAL-QUANTUM"
    },
    {
      "type": "refines",
      "target": "EVID-2022-REAL-QUANTUM-NETWORK-TESTS",
      "note": "Different witness with a widened theoretical gap; significance is not directly comparable."
    }
  ],
  "sources": [
    "SRC-BATLE2025-REAL-COMPLEX"
  ],
  "artifacts": [],
  "uncertainty": "Locality loophole remains open on the IBM device; the result is conditional on real separability and experimental assumptions.",
  "legacy": []
}
---

# Source claim: Batle et al. 2025 real-complex discrimination

## Research design
Three parties A, B and C share states from two sources. A and C use three measurement settings and B uses six. The real-separability constraint allows convex mixtures of tensor-product source states. The authors derive the upper bound analytically and check it with semidefinite programming; it need not be tight.

| Witness quantity | Value |
| --- | ---: |
| Classical bound | 12 |
| Real-separable upper bound | 6√6 ≈ 14.6969 (reported as 14.69) |
| IBM measurement | 15.44 |
| Complex maximum | 18 |

The authors report a result without error mitigation, roughly 0.74 above the real bound and more than 100 standard deviations above it. This significance concerns the reported uncertainty of the witness, not all systematic or model uncertainty. They explicitly state that the small IBM device cannot close the locality loophole.

## GONI relevance and boundary
Separate mathematical constraint, measured value and interpretation. Numerical strength cannot broaden the scope of the theorem. The paper is peer reviewed; this record is not an independent replication or statistical reanalysis. Full text: https://arxiv.org/html/2405.03013v2, sections 1–4.
