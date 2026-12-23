# Communication contracts and time budgets

| Exchange | Mode and payload | Expected recovery |
| --- | --- | --- |
| Browser to backend | Synchronous session-bound JSON, multipart PDF or authorized media stream | Preserve safe form values and refresh status by request key |
| Backend to catalogue | Bounded query, filters, provider cursor and minimal search terms | Label incomplete coverage and preserve provider provenance |
| Backend to AI | Internal authorized question and source handles, bounded response | Hand off to tracked job if accepted for deferred work |
| Dispatcher to processor | Queue envelope with job ID, operation, revision and trace ID | Recheck durable job state and ignore duplicate delivery |
| Processor to provider | Approved minimum text, voice settings or visual instructions | Limit retries, reconcile uncertain charges and withhold invalid replies |
| Worker to backend | Authenticated stage update, attempt, artifact handle and expected revision | Reject stale writers, replay acknowledged completion safely |

Use negotiated schema revisions and correlation IDs across services. A client timeout does not establish that work failed. Look up the original request before retrying a write. Assign downstream deadlines within the request budget and stop speculative calls once evidence or spend constraints fail.
