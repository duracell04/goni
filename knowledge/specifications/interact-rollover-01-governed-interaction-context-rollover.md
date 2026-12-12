---
id: "INTERACT-ROLLOVER-01"
title: "Governed interaction context rollover"
type: "specification"
status: "draft"
implementation_state: "specified_only"
proposition: "When an inference context approaches exhaustion or is replaced, the harness should preserve a recoverable interaction checkpoint and reconstruct an authorised bounded working set under the same logical interaction identity."
domains: ["memory","software","kernel","system"]
aliases: []
relations: [{"type":"depends_on","target":"INTERACT-CONT-01"},{"type":"depends_on","target":"CTX-COMP-01"},{"type":"depends_on","target":"CTX-MISS-01"},{"type":"depends_on","target":"INF-FRAME-01"},{"type":"depends_on","target":"MEM-RETR-01"},{"type":"depends_on","target":"BOUND-01"},{"type":"refines","target":"SPEC-TOOLFAIL-01"}]
sources: ["SRC-PACKER2023-MEMGPT","SRC-ANTHROPIC2025-LONG-RUNNING-HARNESS","SRC-OPENAI-CONVERSATION-STATE","SRC-OPENAI-COMPACTION"]
artifacts: []
uncertainty: "Specified contract only. Checkpoint format, durability, reconciliation, compaction fidelity and thresholds remain unimplemented and untested; external exactly-once effects are not presumed."
legacy: []
---

# Governed interaction context rollover

## State ownership

This is a lifecycle contract over existing planes, not an additional plane. Distinguish (1) authorised original events, messages, source references and tool receipts; (2) versioned derived knowledge, summaries and hypotheses with provenance, validity and supersession; and (3) authoritative current state, including explicit requirements, Work Orders, permissions, pending decisions, progress, action outcomes and unresolved questions. Primary evidence, revisable projections and governed operational state serve different purposes. Memory grants and retention apply to all.

## Rollover protocol

1. Estimate remaining context with runtime token accounting and reserve for output, reasoning and tool results. Identify a safe boundary; rollover may also follow interruption or model migration.
2. Persist authorised accepted events and reconcile in-flight tool operations; record unknown outcomes explicitly. Create a checkpoint referencing the event revision, state revision, Work Order, outstanding actions and evidence anchors.
3. Verify checkpoint integrity and eligibility. Following a crash, restore the most recent valid checkpoint and replay eligible subsequent events.
4. Revalidate current authority, retention and visibility; compile a fresh ContextPack through MEM-RETR-01 and CTX-COMP-01 and serialize under INF-FRAME-01.
5. Resume under the same interaction identity. Record rollover and use CTX-MISS-01 for bounded recovery. Disclose unavailable decisive dependencies and proceed only within supported scope.

Thresholds should adapt to runtime and workload. Successful rollover should be unobtrusive; genuine missing evidence, permissions or resource failures should remain visible.

## Retrieval and authority

Dense, sparse/exact, temporal, graph and hierarchical retrieval can supply evidence candidates. Explicit applicable decisions and constraints are resolved from authoritative structured state and policy before optional candidate selection. Low semantic similarity cannot cancel a binding constraint. Historical messages and summaries remain data, not independent authority grants. Preserve exact wording when required; summaries are regenerable accelerators, not replacements for primary evidence.

## Persistence and portability

A local-first, versioned folder/Markdown representation may project interaction transcripts, decisions, constraints, checkpoints, project links and open questions with machine-readable IDs. Git-like lineage, attribution and diffs aid audit and recovery; GitHub hosting is optional and inappropriate for unrestricted private chat archives. Use the existing Memory Plane/Arrow Spine and eligible adapters, separating physical storage from version-control semantics. Indexes can be rebuilt from permitted source records.

Revision checks or explicit reconciliation address concurrent changes. Durable action IDs, receipts and idempotency keys support safe retries where available. Unknown external outcomes require verification before retry; checkpointing alone cannot guarantee exactly-once external actions. Retention, deletion and revocation extend to primary data, derived memory, indexes, versions, exports and backups according to policy. No retention of private model reasoning is required.

## Engineering precedent

Anthropic's November 2025 report describes Git history, progress files and incremental coding sessions. OpenAI's API documents durable conversation objects and server-side compaction. Neither establishes complete semantic/operational continuity. Opaque compaction is useful but does not substitute for auditable authoritative state. These public facts do not diagnose internal consumer-chat limits.
