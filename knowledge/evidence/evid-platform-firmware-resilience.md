---
id: "EVID-PLATFORM-FIRMWARE-RESILIENCE"
title: "Platform firmware is a distinct resilience boundary"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "Platform resilience requires protection, detection and recovery mechanisms for firmware and associated data."
domains: ["hardware","security","research"]
aliases: []
relations: [{"type":"supports","target":"SYN-LOCAL-AI-TRUST-BOUNDARIES"}]
sources: ["SRC-NIST800193-FIRMWARE"]
artifacts: []
uncertainty: "Guidance does not demonstrate the properties of any candidate GONI board, firmware, boot chain or runtime."
legacy: []
---

# Platform firmware is a distinct resilience boundary

NIST SP 800-193 describes the need to prevent, detect and recover from unauthorized changes to platform firmware. Software-level mediation depends on stated hardware, firmware, kernel and driver trust assumptions. Candidate mitigations include authenticated updates, verified boot and recovery; platform support and threat coverage must be measured separately.
