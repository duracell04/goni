---
id: EVID-GPT-ADA-CPU
title: GPT-Ada processor design under an area constraint
type: evidence
status: draft
implementation_state: not_applicable
proposition: OpenAI reports that a generated 64-bit RISC-V core booted Linux in simulation and estimates
  throughput from simulated execution and clock modelling.
domains:
- hardware
- research
aliases: []
relations:
- type: supports
  target: GONI-SPEC-914D01705CED
  note: Functional simulation and estimates of clock speed answer different questions about a processor.
sources:
- SRC-OPENAI2026-VOYAGER
artifacts: []
uncertainty: The supplied comparison does not establish fabricated performance, yield, power, thermals
  or trust properties.
legacy: []
---

# GPT-Ada processor design under an area constraint

## Reported result

OpenAI specified RV64GC instruction behaviour, memory-sharing rules, a
chip-area limit and a performance target against an out-of-order reference
core. GPT-Ada selected the microarchitecture and wrote register-transfer
level logic. OpenAI used design tools and compared simulated behaviour with
Spike. It showed a Linux boot and memory test in simulation.

At maximum reasoning effort, OpenAI reports that 90% of designs passed all
criteria. Among those passing designs, average estimated throughput was
5.0 times the selected reference. The estimate multiplies simulated
instructions per cycle by estimated maximum clock frequency. Both the
denominator and the selection of passing designs matter.

## What this supports for Goni

For any candidate local processor, separate functional results, design-tool
estimates and measurements on a physical board. A Linux boot exercises one
path. It cannot establish sustained performance per watt, correct behaviour
under every memory interleaving or protection of local authority state.
The comparison supplies no case for changing the Goni hardware baseline.
