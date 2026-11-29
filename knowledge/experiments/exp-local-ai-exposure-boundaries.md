---
id: "EXP-LOCAL-AI-EXPOSURE-BOUNDARIES"
title: "Controlled local AI exposure and isolation evaluation"
type: "experiment"
status: "draft"
implementation_state: "specified_only"
proposition: "A bounded synthetic evaluation can test candidate exposure, authority and recovery invariants without internet-wide scanning."
domains: ["security","network","hardware","software","research"]
aliases: []
relations: [{"type":"tests","target":"PRIN-ADVERSARIAL-DISCOVERABILITY"},{"type":"tests","target":"PRIN-LOCALITY-NOT-AUTHORITY"},{"type":"tests","target":"GONI-PRINCIPLE-E216CB231421"},{"type":"tests","target":"GONI-SPEC-31F371FDA554"}]
sources: []
artifacts: []
uncertainty: "Planned only; no execution, measured values, selected hardware or guarantee."
legacy: []
---

# Controlled local AI exposure and isolation evaluation

**Proposed method.** Use synthetic data and a private, authorized two-node lab with a known endpoint inventory. Compare isolated, explicitly connected and offline configurations. Record externally reachable endpoints by trust zone; observe permitted and denied ingress/egress, restart and connectivity loss; confirm required local workflows can continue without external identity/model services where specified. Test unauthorized tool access to dummy credentials and management APIs, and policy denial of synthetic effect requests. Compare expected receipts with observed events, including failure and denial; evaluate firmware/boot/update/recovery assumptions only on a disposable supported test platform.

**Metrics.** Unexpected reachable endpoint count, unauthorized action count, unexpected external data flow count, receipt coverage within the observed boundary, recovery time, workflow acceptance, compute/energy overhead and stated test coverage. Candidate targets of zero unauthorized effects apply to the finite test suite, not universal proof. Use smallest sufficient mock tests before real-model and hardware qualification. Keep external scanning, production credentials, destructive firmware tests and unapproved infrastructure outside scope.
