---
id: SYN-QUANTUM-HORIZONS-20261204
title: Quantum hardware progress, useful computation, and cryptographic timelines
type: synthesis
status: draft
implementation_state: not_applicable
proposition: Hardware experiments, practical scientific utility, and cryptographic relevance describe distinct milestones with different evidence and plausible time horizons.
domains:
- research
- hardware
- cryptography
aliases: []
relations: []
sources:
- SRC-WILLOW-QEC-2025
- SRC-HELIOS-QEC-2026
- SRC-IBM-STARLING-2026
- SRC-DARPA-QBI-2026
- SRC-MOSCA-PIANI-2026
- SRC-MOSCA-ETSI-2026
artifacts: []
uncertainty: Vendor schedules can slip. A useful workload has to outperform a strong contemporary classical baseline, and expert-elicited ranges are sensitive to the benchmark and how responses are aggregated.
legacy: []
---

# Quantum hardware progress, useful computation, and cryptographic timelines

| Milestone | Evidence at 4 December 2026 |
| --- | --- |
| Small error-corrected experiments | In *Nature*, the Willow team showed that adding redundancy reduced logical-memory error in its surface-code experiment. A December 2026 Quantinuum preprint reports a trapped-ion experiment in which a conventional GPU decoded errors during the computation. |
| First narrow scientific or industrial payoff | IBM targets a 2029 system with 200 logical qubits and 100 million quantum operations. DARPA’s programme examines whether useful computation can exceed its cost by 2033. The 2029–2033 interval is a plausible scenario for an early scientific win based on these milestones. Its realization depends on sustaining low errors through useful circuits, connecting modules, and beating contemporary classical methods at comparable accuracy and total cost. |
| Cryptographically relevant machine | In Mosca and Piani’s 2025 survey, published in 2026, the elicited range for a machine capable of breaking RSA-2048 in 24 hours was 5–15% within five years, 28–49% within ten, and 51–70% within fifteen. |

The reported ranges aggregate pessimistic and optimistic interpretations of the likelihood bands indicated by respondents. The 2024 ten-year range was 19–34% for the same benchmark. The change captures a shift in survey judgments across two years with different sets of respondents. Attribution to particular advances, including AI, would require separate evidence. Other cryptographic systems and operational thresholds can have distinct resource profiles.

A logical qubit encodes quantum information across physical components so that errors can be detected and corrected. The raw device qubit count cannot by itself predict which workloads are feasible. The logical error per operation, circuit depth, decoding latency, interconnects, and end-to-end runtime determine which results can be delivered reliably.
