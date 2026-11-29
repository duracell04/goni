---
id: "EVID-TCP-ENDPOINT-OBSERVABILITY"
title: "TCP state is externally observable under network conditions"
type: "evidence"
status: "draft"
implementation_state: "not_applicable"
proposition: "TCP response semantics can disclose endpoint state without application access."
domains: ["network","research"]
aliases: []
relations: [{"type":"supports","target":"PRIN-ADVERSARIAL-DISCOVERABILITY"}]
sources: ["SRC-RFC9293-TCP"]
artifacts: []
uncertainty: "Middleboxes, filtering, network loss and response attribution limit inference."
legacy: []
---

# TCP state is externally observable under network conditions

RFC 9293 describes reset behavior when a connection does not exist. A listening endpoint can also respond during connection initiation. Transport responses are evidence about observable network behavior, not proof of application identity or exploitability. A silent endpoint may be filtered or unreachable; non-response alone does not prove absence.
