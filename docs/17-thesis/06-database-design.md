# Chapter 6 — Database Design

**Design draft · 10 pages planned.** [Master index](thesis-master-index.md)

## Entity boundaries
A paper record describes an academic work. A document describes one uploaded edition. A chunk describes a locatable range of text. Confusing these entities would make it difficult to support discovery without full text or to explain why two editions have different page numbers. The model allows a saved paper to have no file and a file to await confirmed bibliographic identity.

## Storage and consistency
The metadata store would record ownership, relationships and revisions. Large binary objects require separate access and cleanup policies. A vector partition accelerates retrieval but remains derived from identifiable chunks. A replacement index can be staged while the current revision serves readers.

## Lifecycle
When a source is removed, reads should stop immediately even if physical cleanup takes longer. A deletion inventory should account for chunks, index entries, saved answers and generated media. A restore exercise should establish whether a withdrawn object can reappear from an old backup.

**Still required** — Actual schemas, query plans and deletion evidence.
