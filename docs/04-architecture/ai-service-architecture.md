# Proposed AI processing service

A private FastAPI boundary would accept validated tasks with a short-lived grant, operation, job ID, source versions and requested output schema. A Python processor would read permitted pages, build chunks and embeddings, retrieve eligible passages and return structured results. The application backend would decide which records are eligible.

## Model boundary
Send only approved, necessary passages to the selected model adapter. Gemini is a candidate. Separate instructions from document text and treat claims returned by the model as unverified. Pydantic would check required fields and types. An evidence resolver would reject unknown handles and route uncertain entailment to review.

## Reproducibility
Record extraction policy, embedding revision, retrieval parameters, model selection, prompt revision and returned evidence IDs. Keep raw user content out of operational traces. Indexing and analysis should have separate states so a readable paper can be viewed even when embedding generation is delayed.
