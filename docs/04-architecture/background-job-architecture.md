# Job lifecycle and recovery

## Admission and dispatch
Bind an idempotency key to owner, operation and normalized input revision. Return the same receipt on identical resubmission. Reject key reuse with different content. Persist a pending intent with the durable job, reserve budget and publish only an identifier to the appropriate queue. Use a separate queue for lengthy media tasks.

## Proposed states
Queued work becomes running when leased. A running job may wait for review, enter retry delay, fail, be cancelled or complete. Waiting work resumes only after required corrections or approval. A published artifact requires a complete manifest and an active source. Report stage names instead of invented progress percentages.

## Example failure
A worker encodes a video and loses its connection before acknowledging completion. After lease expiry, a replacement checks the durable record. If already published, acknowledge without charging again. Otherwise verify staged output, source validity and attempt ownership before reuse. Bound retries with increasing delay and jitter. Move exhausted work to manual review. Periodically reconcile abandoned intents, stale leases and unreferenced temporary files.
