---
id: "EVID-INTERNET-WIDE-DISCOVERY"
title: "Internet-wide measurement makes public endpoints discoverable"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "High-performance measurement of public IPv4 space is feasible at internet scale."
domains: ["network","research"]
aliases: []
relations: [{"type":"supports","target":"PRIN-ADVERSARIAL-DISCOVERABILITY"}]
sources: ["SRC-DURUMERIC2013-ZMAP","SRC-ADRIAN2014-ZMAP"]
artifacts: []
uncertainty: "Historical measurements depend on scope, bandwidth, filtering and loss; no universal discovery latency or compromise probability follows."
legacy: []
---

# Internet-wide measurement makes public endpoints discoverable

**Reported observation.** The 2013 ZMap research demonstrated an IPv4 survey in under 45 minutes; the 2014 work demonstrated a single TCP-port public IPv4 survey in about 4.5 minutes with adequate bandwidth. The latter is a historical performance result, not a guarantee of complete observation or a latency bound for any host.

**GONI interpretation.** Treat discoverability of publicly reachable interfaces as an environmental assumption. Low marginal discovery cost supports an adversarial model rather than relying on secrecy of addresses. This does not establish reachability, vulnerability, successful intrusion or a claim about GONI performance.
