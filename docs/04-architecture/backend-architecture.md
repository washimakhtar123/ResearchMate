# Proposed application backend

The Express boundary would parse requests, apply size and rate limits, resolve sessions and validate request shapes. Application services would enforce project ownership, source eligibility and cost policy. Repositories would combine owner and resource filters in reads and writes. Never accept an owner supplied in a request body.

## Workflow coordination
Store a request key, a snapshot of inputs and an intent for work together before returning a job receipt. A dispatcher would publish pending intents to a queue and reconcile undelivered work. Workers return typed results through a private contract. The backend would check the expected revision, publish at most one output and maintain activity history.

## Integration responsibilities
Discovery adapters map provider records into a common form with original identifiers. Export adapters receive a reviewed revision, references and layout settings. They would produce comparison reports, review documents, bibliography files and presentations under private keys. A download route must enforce the same policy as its parent project.
