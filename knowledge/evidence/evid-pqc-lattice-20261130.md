---
id: EVID-PQC-LATTICE-20261130
title: Anthropic’s lattice result and the security of ML-KEM and ML-DSA
type: evidence
status: draft
implementation_state: not_applicable
proposition: The published Anthropic result improves asymptotic scaling for certain structured-lattice problems while the reported method remains more expensive than previous approaches at standardized ML-KEM and ML-DSA parameter sets.
domains:
- research
- cryptography
aliases: []
relations: []
sources:
- SRC-ANTHROPIC-LATTICES-2026
- SRC-CIRG-LATTICES-2026
- SRC-NCSC-LATTICES-2026
- SRC-NIST-FIPS-203
- SRC-NIST-FIPS-204
artifacts: []
uncertainty: The review is an initial assessment of a specific reported method. The cost comparison depends on the method, chosen parameters, and attack model. Future algorithmic improvements are open.
legacy: []
---

# Anthropic’s lattice result and the security of ML-KEM and ML-DSA

On 30 November 2026, Anthropic released four papers on lattice problems and a Lean formalization. Anthropic attributes the results to an internal research Claude model. The most discussed paper gives a theoretical quantum algorithm with improved asymptotic scaling for certain structured-lattice problems. Asymptotic scaling describes how cost grows as a mathematical parameter grows. CIRG points out that the improvement concerns growth in the degree of a component, while the NIST parameter sets vary security level by changing the number of components at a fixed degree.

The 21-member Cryptography Incident Review Group issued an initial assessment. It judged that the proposed method would require far more than \(2^{1000}\) quantum operations against even the smallest parameter sets it considered, ML-KEM-512 and ML-DSA-44, under assumptions favorable to the method. This is a scale comparison for that particular method. Previous approaches were cheaper at these parameter sizes and still far beyond practical reach. The UK NCSC assessed the public papers on 1 December and retained its migration guidance.

FIPS 203’s ML-KEM establishes shared key material. FIPS 204’s ML-DSA provides digital signatures. The former addresses the confidentiality of a recorded session when properly integrated into a protocol. The latter addresses authenticity and integrity. The papers sharpen questions about the long-run behavior of particular mathematical constructions and leave the practical conclusion of the expert assessment intact.
