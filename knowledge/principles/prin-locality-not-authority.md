---
id: "PRIN-LOCALITY-NOT-AUTHORITY"
title: "Locality does not imply sovereignty or authority"
type: "principle"
status: "draft"
implementation_state: "specified_only"
proposition: "Data, inference, execution, authorization, dependencies and independent verification must be assessed separately."
domains: ["system","software","hardware","security"]
aliases: []
relations: [{"type":"refines","target":"GONI-DECISION-7CD481DA15B7"},{"type":"supports","target":"GONI-DECISION-81614B66F11B"},{"type":"supports","target":"GONI-DECISION-E5B906550794"}]
sources: ["SRC-NIST800207-ZERO-TRUST","SRC-DOCKER-DAEMON-PROTECTION"]
artifacts: []
uncertainty: "Analytical distinction, not a measured sovereignty score or mandatory hardware architecture."
legacy: []
---

# Locality does not imply sovereignty or authority

Represent locality as a vector of data residence/access, inference location, tool execution location, policy and decision authority, external dependency/recovery constraints, and verification independence. Physical co-location is neither necessary nor sufficient for all properties. A local model can still depend on cloud identity, telemetry, updates or tool execution. Preserve explicit network effects and locally owned authorization while comparing actual boundary enforcement. Avoid collapsing these dimensions to a binary local/cloud label.
