---
id: EVID-AI-QUANTUM-DECODING
title: Machine learning for quantum error decoding
type: evidence
status: draft
implementation_state: not_applicable
proposition: Neural decoders can improve error inference on specified quantum error-correction benchmarks and can be co-designed with classical hardware to improve real-time throughput.
domains:
- research
- hardware
- ai
aliases: []
relations: []
sources:
- SRC-BAUSCH-ALPHAQUBIT-2024
- SRC-JIN-RAPIDS-2026
artifacts: []
uncertainty: Comparisons depend on the code, noise regime, input measurements, and baseline. Throughput and feedback latency address different system constraints.
legacy: []
---

# Machine learning for quantum error decoding

Bausch and colleagues’ peer-reviewed AlphaQubit study trained a neural decoder to infer logical errors from repeated measurements of an error-correcting code. The paper reports better decoding accuracy than its evaluated baselines on data from Google’s Sycamore processor. Decoder accuracy matters because lower logical error can reduce the physical overhead required for a specified reliability target, conditional on performance at scale.

Real-time operation adds a second constraint. The November 2026 Rapids preprint reports a neural decoder co-designed with a field-programmable gate array. For its distance-19 benchmark, the FPGA kept pace with one measurement round per microsecond while returning individual decisions with about 20 microseconds of latency. A device can keep up with an incoming stream while still imposing decision delay. Both quantities matter when the result of decoding must steer subsequent operations.

These studies establish an engineering contribution of classical machine learning. A platform-level speedup would also require evidence about manufacturing yield, calibration, repeated operations, control electronics, and behavior under realistic correlated noise. The studies measure decoder performance and leave the size of any calendar acceleration open.
