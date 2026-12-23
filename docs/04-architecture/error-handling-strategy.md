# Failure handling and user communication

Return a stable error code, safe message, retry guidance, optional field details and trace ID. Localize failures to a file, source or scene where possible. Never echo raw provider responses, stack traces or local paths.

| Situation | Public behavior | Internal response |
| --- | --- | --- |
| Invalid form or file | Explain the field or file rejection | Keep eligible siblings independent |
| Missing session or foreign object | Request sign-in or return indistinguishable unavailable response | Log policy event without disclosing object contents |
| Version conflict | Offer reload and manual merge | Preserve both revision identifiers |
| No supporting evidence | Show an explicit unanswered state | Record evidence coverage separately from service health |
| Budget exhausted | Explain pause and retain draft | Stop dispatch, include pending reservations |
| Provider timeout | Indicate delay or temporary failure | Retry only safe operations and reconcile uncertain completion |
| Corrupt media | Disable download and offer correction | Retain safe checkpoints, purge failed binaries |

For a partially extracted study, disclose which pages are excluded in every downstream output. A retry that changes inputs creates a new revision. Repeated retries of unchanged work must remain bounded.
