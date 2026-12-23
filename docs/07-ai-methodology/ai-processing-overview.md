# From scholarly material to reviewable claims

The proposed AI workflow separates recovering document text, identifying relevant passages, interpreting them and checking generated claims. At each step retain what a reviewer needs to reconstruct the transformation. A user should be able to inspect a PDF before any model processes it.

## Common evidence record
Each factual claim would carry its wording, attribution class, document version, supporting span IDs, page and optional section, generation revision and review state. Distinguish author statements, reported measurements, reader notes and model interpretations. Label a catalogue abstract as an abstract with a record ID. Never assign an invented page to it.

A proposed model may condense supplied passages into typed fields. Validate structure, resolve locators and inspect semantic support independently. A well-formed response can still reverse a conclusion. Use disagreements as inputs to review and [evaluation](ai-evaluation-plan.md). Related transformations are detailed in the [RAG method](rag-methodology.md) and [video plan](../08-video-generation/video-generation-overview.md).
