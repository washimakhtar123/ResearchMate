# Chapter 5 — System Architecture and Design

**Design draft · 18 pages planned.** [Master index](thesis-master-index.md)

## Architectural decomposition
The design assigns authority over projects to an application API. A browser may present a document identifier, but only the API can determine whether the authenticated account can read that version. A processing request should carry a narrow authorization grant so that a worker receives only the inputs required for one job.

## Interactive and deferred work
A project list has a bounded response path. A video may outlast the browser session that requested it. A durable receipt decouples that session from processing while allowing the reader to check progress later. A background queue introduces a second question — what should happen if work is delivered twice?

## Recovery design
The proposed answer binds a logical request to a stable key and an input revision. A replacement worker checks prior completion before repeating expensive processing. A conditional publication step would block a late result if its source was withdrawn. Later implementation evidence should demonstrate both duplicate delivery and withdrawal during work.

**Still required** — Implementation diagrams and interface evidence.
