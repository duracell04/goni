---
id: GONI-SPEC-MULTIMODAL-INTENT-01
title: Bounded multimodal intent and action
type: specification
status: draft
implementation_state: specified_only
proposition: The blueprint specifies that speech, text and optional device events
  produce bounded intent proposals whose effects require independent capability and
  policy checks.
domains:
- harness
- hardware
- control
aliases: []
relations:
- type: depends_on
  target: GONI-PRINCIPLE-2A48B2D4DA86
sources:
- SRC-AMERSHI2019-HUMAN-AI-INTERACTION
artifacts: []
uncertainty: This is a proposed contract. Device compatibility, latency, security
  properties and usability require implementation and testing.
legacy: []
---

# Bounded multimodal intent and action

The proposed interface accepts text, speech or an optional device event through replaceable adapters. An adapter associates a capture with its source, session and time window, and reports interruption or loss. A physical button can signal a request to capture within a paired session. Permission to retain, transmit or act on content remains a separate decision.

The harness converts captured material into an inspectable intent proposal with the requested operation, arguments and uncertainty. Ambiguity or missing arguments lead to a request for clarification. The control plane checks the principal's mandate, tool capability, destination and required confirmation before an effectful operation. The executor records the outcome and handles retries using bounded, idempotent operations where supported.

The interface should expose capture state, proposed effects and outcomes, and support interruption. Revocation and loss of a device should stop new capture and invalidate the relevant session. Any stored trace follows the applicable retention and access policy.

A phone microphone, headset or dedicated peripheral may supply audio. Hardware selection remains conditional on measured usability, lifecycle cost and security properties. No runtime implementation or enforcement is established by this specification.
