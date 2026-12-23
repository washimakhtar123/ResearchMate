# Technical feasibility study

## Assessment
The architecture is a plausible prototype subject to four independent demonstrations. A successful UI would leave the difficult questions of evidence quality and media production unresolved. Defer any production claim until integrated tests exist.

| Decision point | Proposed later experiment | Response if the experiment fails |
| --- | --- | --- |
| Readability | Compare parsed paragraphs, page numbers, headings and tables with hand-labelled single and multi-column PDFs | Restrict supported layouts and flag inaccessible sections |
| Grounding | Compare semantic retrieval with a keyword baseline under identical source masks | Inspect missed evidence, revise segmentation and retain lexical fallback |
| Provider dependence | Exercise consent, timeout, metadata omissions and budget exhaustion using fixtures before any live request | Offer a paper-only path or suspend affected generation |
| Video capacity | Measure speech duration, frames per second of rendering, peak memory and temporary space on an available host | Reduce preview complexity, serialize jobs and review final quality separately |

The feasibility decision depends on the [resource inventory](resource-requirements.md), source permissions, reproducible evaluation and funds. Development should preserve the ability to demonstrate document inspection during a provider outage.
