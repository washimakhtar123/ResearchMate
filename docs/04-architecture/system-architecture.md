# Proposed system architecture

ResearchMate would present a single application API over four processing boundaries. A React client would handle interaction. A Node.js backend would authorize requests and own project state. A Python service would interpret documents. A separate video worker would assemble media. The boundaries describe responsibilities and can share a host for a limited demonstration.

## Information ownership
MongoDB would hold identities, paper records, processing state, evidence locators and manifests. Private file storage would hold PDFs and generated binaries. FAISS indexes would be rebuildable retrieval aids. Redis and BullMQ would coordinate work. A durable job record remains authoritative if a queue message disappears.

## Request paths
A project read needs a bounded API and database round trip. A search adds a catalogue adapter. An interactive question has a strict time budget and may become a tracked job. Extraction, indexing, complex exports and video rendering return receipts. Reopening the project retrieves their current state.

See [Figure 1](../14-diagrams/01-system-architecture.md), [service contracts](service-communication.md) and the [technology comparison](../20-architecture-decisions/technology-options.md). Service separation makes resource limits explicit at the cost of more failure paths, schema coordination and operational work.
