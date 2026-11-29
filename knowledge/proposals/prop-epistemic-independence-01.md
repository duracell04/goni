---
status: "draft"
aliases: []
artifacts: []
legacy: []
id: "PROP-EPISTEMIC-INDEPENDENCE-01"
title: "Epistemic independence under versioned scientific retrieval"
type: "proposal"
implementation_state: "specified_only"
proposition: "A local-first delegated reasoning system should preserve independently inspectable source revisions and the provenance of consequential judgment calls, because source freshness and factual accuracy alone do not ensure human epistemic independence."
domains: ["research","memory","governance","agent","system"]
relations: [{"type":"depends_on","target":"MEM-RETR-01","note":"Use existing governed retrieval and provenance boundaries."},{"type":"refines","target":"GONI-GLOSSARY-C58A2FBFC264","note":"Candidate operational meaning of epistemic sovereignty."}]
sources: ["SRC-HERDAGDELEN2026-JUDGMENT-CALLS"]
uncertainty: "Candidate design, not an adopted normative contract or validated mechanism; workflow friction, costs and effects on judgment quality remain unmeasured."
---

# Epistemic independence under versioned scientific retrieval

## Problem

Accurate evidence can still be selectively ranked, framed and interpreted. Common models or retrieval policies may correlate judgments across nominally independent workflows; this is a hypothesis, not an observed outcome of the cited study. Local inference changes deployment control, not necessarily epistemic influence.

## Candidate design within existing boundaries

- Treat institutional repositories as authorized evidence inputs. Ingest publication, revision, correction and retraction events as stable knowledge-unit identifiers with immutable revisions, methods, limitations, primary evidence, review status, access rights and attribution.
- Incrementally recompute affected embeddings and index entries. Record embedding-model revision, corpus/index snapshot, retrieval/ranking configuration, model-bundle revision and source references for material outputs. Retrieval-time context updates are distinct from parameter updates; training or fine-tuning requires a separate authorized and evaluated release.
- Preserve disagreement and supersession. Surface dependent claims for review following corrections or withdrawals, subject to lawful retention and access controls. Observable retrieval and dependency records establish neither scientific validity nor causal source influence.
- Where consequential judgment warrants review, capture the principal's provisional criteria before model advice where practical; show materially defensible alternatives, attribute assumptions and test conclusion sensitivity. An agent's self-critique is not automatically independent verification.
- Separate formal authority from epistemic judgment. Calibrate review friction to consequence and use independent evidence or evaluation when warranted. Human confirmation, citations, multiple model brands and local deployment do not establish independence on their own.

No new service, permission, trust boundary, mandatory approval per routine task, or runtime guarantee is introduced. Existing memory, kernel and receipt contracts remain authoritative. University participation, access rights and compensation depend on external agreements.

## Open questions

How much provenance is useful at each consequence level? What freshness and correction-propagation bounds are realistic? Evaluate via EXP-EPISTEMIC-INDEPENDENCE-01 before adopting new requirements.
