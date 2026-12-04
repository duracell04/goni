---
id: EVID-AI-QUANTUM-PROGRAMS
title: AI-assisted quantum program design
type: evidence
status: draft
implementation_state: not_applicable
proposition: Formally checked AI-assisted circuit design reduced the estimated resource cost of selected quantum simulation routines in a 2026 preprint.
domains:
- research
- hardware
- ai
aliases: []
relations: []
sources:
- SRC-SHIROBOKOV-QUANTUM-2026
- SRC-DEEPMIND-QUANTUM-2026
artifacts: []
uncertainty: Estimates depend on the selected simulation and resource model. Formal verification establishes the specified mathematical properties within its model, while system-level runtime and scientific payoff remain separate empirical questions.
legacy: []
---

# AI-assisted quantum program design

Shirobokov and colleagues used teams of Gemini agents to propose alternative quantum programs and Lean to check mathematical correctness and estimate cost. The November 2026 preprint reports reductions of about 12-fold, 8-fold, and 2.5-fold in its chosen resource estimates for subproblems related to fusion, photochemistry, and drug metabolism, respectively. Google’s companion explanation reports that the fusion example also lowered required error-corrected qubits from 5,650 to 4,338.

The fusion cost metric combines qubit requirements and operations. The order-of-magnitude improvement describes that modelled cost, while the qubit figures give the remaining memory scale. These are prospective circuit results, with formal verification under the model. A calculation with those requirements still has to be built and run on compatible hardware.

This is a second route by which AI could bring an application forward. Better decoders can improve the machine that runs a circuit. Better circuits can lower the demands on the machine. The results identify specific resource savings, with no defensible conversion into a fixed number of years across the field.
