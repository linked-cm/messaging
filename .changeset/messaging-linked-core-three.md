---
"@linked.cm/messaging": minor
---

Support Linked Core 3. The messaging engine keeps its Linked package identity,
its `Messaging` seam, the in-memory store and the chat client unchanged.
`@linked.cm/messaging/package` no longer exports `linkedOntology` (Linked Core 3
removed it; messaging has no ontology). Messaging 0.3.x remains available for
applications on Linked Core 2.
