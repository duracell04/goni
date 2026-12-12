---
{
  "id": "EVID-SHUMAILOV2024-MODEL-COLLAPSE",
  "title": "Recursive training can degrade learned distributions",
  "type": "evidence",
  "status": "draft",
  "implementation_state": "not_applicable",
  "proposition": "Shumailov et al. demonstrate loss of information in recursively trained models as generated samples replace original data under studied conditions.",
  "domains": [
    "research",
    "agent",
    "memory",
    "system"
  ],
  "aliases": [],
  "relations": [
    {
      "type": "supports",
      "target": "DREAM-01"
    }
  ],
  "sources": [
    "SRC-SHUMAILOV2024-MODEL-COLLAPSE"
  ],
  "artifacts": [],
  "uncertainty": "Training-distribution collapse is not the same mechanism as retrieval-memory contamination; the GONI implication is an analogy.",
  "legacy": []
}
---

# Recursive training can degrade learned distributions

## Finding

Recursive training can erode representation of the original distribution, including rare observations.

## GONI interpretation

Preserve original observations and derivation boundaries; repeated synthetic outputs do not acquire independent evidential weight.
