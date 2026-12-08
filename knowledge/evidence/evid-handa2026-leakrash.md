---
id: EVID-HANDA2026-LEAKRASH
title: "Case study of leakrash #2611 and synthetic-data provenance"
type: evidence
status: draft
implementation_state: not_applicable
proposition: "Sogen Handa's announced installation uses fictional personal records and live network visualization to stage a hypothesis about the value of unauthenticated data. The available record documents the artwork and its intent, while the proposed market effect remains unmeasured."
domains:
- memory
- research
- security
aliases:
- leakrash-2611
relations:
- type: supports
  target: GONI-SPEC-A742123055E0
  note: "Illustrates the need for evidence that confirms the proposition independently of its synthetic lineage."
- type: supports
  target: GONI-SPEC-341F43600D0F
  note: "Illustrates why an imported file and a claim derived from it need distinct provenance."
sources:
- SRC-HANDA2026-LEAKRASH
- SRC-RYO2026-LEAKRASH
- SRC-NEDELCU2026-LEAKRASH
- SRC-DUNNE-RABY2013-SPECULATIVE
- SRC-LOPEZPAZ-OQUAB2017-C2ST
- SRC-SNOKE2018-SYNTHETIC-UTILITY
- SRC-AKERLOF1970-LEMONS
- SRC-NIST2025-IDENTITY-PROOFING
- SRC-W3C2013-PROV
artifacts: []
uncertainty: "Public accounts derive substantially from Handa's announcements. The record count and the generation and deployment details are artist-reported. Dataset fidelity, the completed exhibition, downstream circulation, transactions, and market effects were not independently established in the sources reviewed as of 8 December 2026."
legacy: []
---

# Case study of *leakrash #2611* and synthetic-data provenance

## The installation

On 28 November 2026, Japanese media artist Sogen Handa announced a work in progress later reported as *leakrash #2611*. He described a deliberately exposed decoy server intended to hold **600 million AI-generated fictional personal records**, with incoming access and attack attempts mapped on a screen in real time. Reporting describes a second display showing records with fields such as names, birth dates, and addresses. Handa announced a planned exhibition at Tokyo University of the Arts in Yokohama for 15–17 January 2027. These sources establish what he announced. The figure counts reported records, and the reporting leaves the generator, dataset quality, and downstream distribution uncertain. [Handa, 2026](https://x.com/sogen_handa/status/2126672209993408689) · [RYO, 2026](https://mediadogs.jp/2026/12/01/sogen-handa-fake-personal-data-art/) · [Nedelcu, 2026](https://www.notebookcheck.net/Japanese-artist-baits-hackers-with-600-million-fake-identities.1469426.0.html)

As **networked media art**, the work uses network events and synthetic records as its material. The changing map lets gallery visitors witness activity that normally remains invisible, while the record display gives the abstract volume a human scale. Read through Dunne and Raby's speculative-design framework, the installation makes a hypothetical market intervention tangible. Could abundant plausible fiction reduce what buyers pay for purportedly stolen personal information? Activity on the display is a possible measure of interaction with the decoy. Testing the market claim would separately require evidence of downstream circulation, buyer exposure, and changed transactions or prices. [Dunne and Raby, 2013](https://mitpress.mit.edu/9780262019842/speculative-everything/)

## What a classifier can learn

| Evidence available | Inference it supports |
| --- | --- |
| One tabular record | Internal consistency. A contradictory date can flag a quality issue, and an ordinary-looking row remains compatible with either origin. Genuine records can contain errors. |
| A batch and labelled reference data | Statistical separability. A classifier can learn differences in the frequency of field combinations, repeated templates, or missing values. The learned signal may be specific to the sampled generator, source, or export format. |
| An independent, authoritative record or an issuer-signed assertion | Claim-specific corroboration. Signature validation can establish who signed which bytes under the applicable trust model. Separate evidence may still be needed to establish the assertion's accuracy, currency, or linkage to a person. |

A simple illustration uses two binary fields in a fictional inventory table. Both datasets contain 50% of each item class and 50% of each delivery mode. In one dataset each item class always uses the same delivery mode, while independent sampling in the other produces all four combinations. The single-field frequencies are identical and the joint distributions differ. A held-out classifier or propensity-score comparison can detect that difference. A useful evaluation controls for export-format artifacts, holds out entire sources or generators when testing transfer, and reports its class balance. [López-Paz and Oquab, 2017](https://arxiv.org/abs/1610.06545) · [Snoke et al., 2018](https://doi.org/10.1111/rssa.12358) · [NIST, 2025](https://pages.nist.gov/800-63-4/sp800-63a.html)

The limiting case assumes equal prior probabilities and the same probability distribution over **all available observations**, including batch patterns if the classifier sees a batch. With those assumptions the label is independent of what the model sees, so the best expected classification accuracy is 50%. A particular classifier scoring near chance establishes only the limits of that test. An observed difference can support attribution within a defined comparison, while confirmation of a claim about the world requires evidence for that claim. [López-Paz and Oquab, 2017](https://arxiv.org/abs/1610.06545)

## What the market mechanism assumes

In a simplified model, let `p` be the buyer's estimated genuine share of the offered bundle, `v_g` and `v_s` the respective per-record values of genuine and synthetic records, and `c` the per-record cost of verification. A risk-neutral buyer with additive values would value the average row at `p × v_g + (1 − p) × v_s − c`. If `v_g = 1`, `v_s = 0`, and `c = 0`, a fall in `p` from 0.9 to 0.5 reduces the illustrative value from 0.9 to 0.5 units. These are hypothetical inputs. The model holds other factors fixed and abstracts from seller reputation, quality tiers, duplicates, changing verification costs, and differing downstream uses. It applies Akerlof's information-asymmetry framework as an analogy. [Akerlof, 1970](https://doi.org/10.2307/1879431)

The relevant `p` concerns the bundle a buyer encounters. A separate decoy can affect it if the records enter the same pool and are difficult to attribute. Evidence that authenticates the origin of a genuine bundle can sustain a separate valuation. The causal chain runs from generation through distribution and credible mixing to changed buyer beliefs and buying behavior. The public sources reviewed document the announced installation and leave those downstream steps open. Accidental matches between generated details and real people are a separate ethical uncertainty. [RYO, 2026](https://mediadogs.jp/2026/12/01/sogen-handa-fake-personal-data-art/) · [Nedelcu, 2026](https://www.notebookcheck.net/Japanese-artist-baits-hackers-with-600-million-fake-identities.1469426.0.html)

## Relevance to GONI

The case illustrates why plausibility and agreement are insufficient grounds for confirmation. In an illustrative local-first workflow, GONI imports a spreadsheet and two later summaries that trace back to it. The files can be retained as source material and derivatives with shared lineage. A claim in the spreadsheet still needs qualifying evidence for promotion into operational memory as a fact. Where a consequential workflow depends on that claim, the relevant decision is whether its evidence meets the existing confirmation policy. Format checks and anomaly scores help describe the material, and a hash can identify the exact bytes examined. The authority of an assertion depends on its source and the evidence for the specific claim. [Source and derived-artifact separation](../specifications/goni-spec-341f43600d0f-2-1-source-and-derived-artifact-separation.md) · [Confirmed vs speculation thresholds](../specifications/goni-spec-a742123055e0-5-1-confirmed-vs-speculation-thresholds.md) · [W3C PROV, 2013](https://www.w3.org/TR/prov-overview/)
