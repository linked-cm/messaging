---
"@linked.cm/messaging": minor
---

Support Linked Core 3. The messaging engine keeps its Linked package identity,
its `Messaging` seam, the in-memory store and the chat client unchanged.
`linkedOntology` is no longer exported, from either `@linked.cm/messaging/package`
or the root `@linked.cm/messaging` (which re-exports `./package`): Linked Core 3
removed it, and messaging has no ontology. Messaging 0.3.x remains available for
applications on Linked Core 2.
