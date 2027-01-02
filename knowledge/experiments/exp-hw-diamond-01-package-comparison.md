---
id: EXP-HW-DIAMOND-01
title: Would a bonded diamond spreader improve quiet local inference?
type: experiment
status: draft
implementation_state: not_applicable
proposition: Compare sustained inference at equal noise and package power to assess whether better heat spreading would benefit the compact GONI appliance.
domains:
- hardware
- evaluation
aliases: []
relations:
- type: derived_from
  target: EVID-HW-DIAMOND-01
  note: The published test vehicle motivates a matched comparison without predicting the effect size.
- type: tests
  target: GONI-SPEC-C90B69DCA9AD
  note: Covers thermal throttling under the tested loads and ambient conditions only.
- type: refines
  target: GONI-IMAP-288C5D6EEC2E
  note: Adds a comparison for a future package option while preserving the reference parts list.
- type: depends_on
  target: GONI-IMAP-66C7740C369F
  note: Cover both the continuous workload and reasoning bursts.
sources:
- SRC-FRAMEWORK-DESKTOP-HEATSINK
artifacts: []
uncertainty: No GONI measurements or matched supplier samples are available in this record.
legacy: []
---

# Would a bonded diamond spreader improve quiet local inference?

**Proposed experiment.** The [published temperature drops](../evidence/evid-hw-diamond-01-heat-spreaders.md) belong to other packages. The relevant outcome here is useful work within the appliance’s acoustic and power limits.

1. **Establish the constraint.** Use the [reference mainboard](../implementation-maps/goni-imap-96f8d33609cd-3-summary-bom-table-technical.md) with its [supplied heat sink](https://frame.work/products/framework-desktop-heatsink) and a documented fan. Run continuous encoding, repeated reasoning bursts and sustained decoding after warm-up. Log inlet and peak junction temperatures, actual package power, clocks, throttle reasons, tokens/s and A-weighted sound pressure at a fixed distance. Check whether adjusting airflow or the fan curve resolves the shortfall. A power limit or memory bottleneck alone gives little reason to pursue a package change.
2. **Compare like packages if available.** Request matched supplier assemblies with conventional and bonded diamond spreaders. Hold silicon thickness, heat source geometry, cooler, enclosure, firmware, model, precision, prompts and intake temperature fixed. Document bond construction and sensor locations. If the stacks differ elsewhere, attribute the result to the full assembly. A loose shim would test a different intervention.
3. **Separate temperature from utility.** At matched dissipated power and fan speed, compare peak junction rise above inlet temperature. Then match the acoustic ceiling and power cap, and compare sustained tokens/s, time to thermal throttling and wall joules per generated token. Alternate run order, repeat across samples and report run counts, spread, sensor uncertainty and any runs that never throttle.

Set the smallest useful throughput gain and acceptable energy cost before testing. Revisit the bill of materials only if the gain clears those criteria and measurement uncertainty, and the supplier can document availability, cost and bond reliability under thermal cycling. A cooler sensor reading alone leaves the reference design unchanged.
