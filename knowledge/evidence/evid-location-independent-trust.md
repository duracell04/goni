---
id: "EVID-LOCATION-INDEPENDENT-TRUST"
title: "Network location does not establish trust"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "Zero Trust Architecture rejects implicit trust based solely on network location or asset ownership."
domains: ["network","security","research"]
aliases: []
relations: [{"type":"supports","target":"PRIN-LOCALITY-NOT-AUTHORITY"}]
sources: ["SRC-NIST800207-ZERO-TRUST"]
artifacts: []
uncertainty: "Enterprise guidance is not an implementation proof or direct local AI evaluation."
legacy: []
---

# Network location does not establish trust

NIST SP 800-207 requires resource-focused authentication and authorization rather than trusting assets simply because they are inside a perimeter or owned by an enterprise. Local execution can change exposure and dependencies; it cannot by itself establish authorization, isolation or trustworthiness.
