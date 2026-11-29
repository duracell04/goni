---
id: "EVID-DAEMON-AUTHORITY"
title: "Infrastructure daemon access confers management authority"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "Access to an infrastructure management socket can confer authority beyond ordinary application execution."
domains: ["software","security","research"]
aliases: []
relations: [{"type":"supports","target":"GONI-DECISION-81614B66F11B"},{"type":"supports","target":"PRIN-LOCALITY-NOT-AUTHORITY"}]
sources: ["SRC-DOCKER-DAEMON-PROTECTION"]
artifacts: []
uncertainty: "Effective privileges depend on daemon configuration, identities, rootless mode and host isolation."
legacy: []
---

# Infrastructure daemon access confers management authority

Docker documentation distinguishes the default local socket from explicitly configured remote access protected by SSH or TLS. Treat daemon socket authorization as a management-plane boundary. Local presence of a daemon is not a reason to expose its socket to model or tool processes. The exact resulting host authority depends on configuration.
