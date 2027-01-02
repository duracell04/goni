---
id: GONI-IMAP-564207FE6F2A
title: Goni Hardware - Overview (MVP)
type: implementation-map
status: draft
implementation_state: specified_only
proposition: 'Last refreshed: **2026-01-03** This folder contains everything related to the **physical Goni node**: the box you put on a desk or shelf, the components inside it, how it behaves in the real world (noise, thermals, reliability), and how multiple boxes can work together as a small cluster.'
domains:
- hardware
aliases: []
relations: []
sources: []
artifacts: []
uncertainty: Preserved from the legacy draft without status promotion or newly inferred evidence strength.
legacy:
- path: blueprint/hardware/00-overview.md
  heading: Goni Hardware - Overview (MVP)
  revision: a7f653c2ecb06e74e76c340525db7b4d6a7c10ec
---

# Goni Hardware - Overview (MVP)

> Status boundary: this is a migrated draft. For `specified_only` nodes, present-tense or enforcement language below states intended contract behavior, not observed implementation, verification, or non-bypassability.

# Goni Hardware - Overview (MVP)

Last refreshed: **2026-01-03**

This folder contains everything related to the **physical Goni node**:

- the box you put on a desk or shelf,
- the components inside it,
- how it behaves in the real world (noise, thermals, reliability),
- and how multiple boxes can work together as a small cluster.

The goal of the hardware work is to define and build a **small, quiet, robust AI appliance** that:

- runs a powerful personal AI assistant locally,
- can stay on 24/7 in a normal home or office,
- can be combined with other Goni nodes over the network,
- can evolve over the next hardware generations without redesigning everything.

We stay **technology-agnostic at the product level**, but we still converge on concrete **reference SKUs** for the MVP so that mechanical/electrical/software can be validated end-to-end.

## Power and cooling research

The [diamond heat spreader review](../evidence/evid-hw-diamond-01-heat-spreaders.md) explains what the measured temperature drops mean for a compact appliance. The [proposed comparison](../experiments/exp-hw-diamond-01-package-comparison.md) asks whether a different processor package could sustain faster inference at the same noise and power limits.

---
