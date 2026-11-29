---
id: "PRIN-ADVERSARIAL-DISCOVERABILITY"
title: "Adversarial discoverability is a design assumption"
type: "principle"
status: "draft"
implementation_state: "specified_only"
proposition: "Design publicly reachable endpoints as discoverable and distinguish discovery from reachability, vulnerability and compromise."
domains: ["network","security"]
aliases: []
relations: [{"type":"refines","target":"NET-01"},{"type":"supports","target":"GONI-DECISION-E5B906550794"}]
sources: ["SRC-DURUMERIC2013-ZMAP","SRC-ADRIAN2014-ZMAP","SRC-RFC9162-CT","SRC-RFC9293-TCP"]
artifacts: []
uncertainty: "Ingress policy is a candidate extension; existing NET-01 principally governs egress. No enforcement claim."
legacy: []
---

# Adversarial discoverability is a design assumption

Discovery can follow from public metadata or transport observation; reachability depends on the network and service policy; vulnerability depends on exploitable weaknesses; compromise requires an unauthorized effect. These are distinct predicates, not a mandatory temporal sequence. Specify deliberately exposed ingress separately from mediated egress, and document relevant external metadata disclosure. Test only controlled or authorized assets.
