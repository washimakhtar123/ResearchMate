# Proposed resource inventory

All routes are conceptual under /api/v1. P denotes /projects/{p}. Operations require a valid session except registration, proof exchange, recovery and sign-in. Every nested lookup checks parent and owner. Mutating submissions for billable or queued work require an idempotency key. Families map to the [catalogue](../02-requirements/functional-requirements.md).

| Family | Method and relative path | Request | Expected response | Case to handle |
| --- | --- | --- | --- | --- |
| AUTH | POST /accounts, /verifications, /recoveries, /resets | Registration fields or purpose-specific proof | Neutral receipt or verified change | Invalid or consumed proof |
| AUTH | POST /sessions, DELETE /sessions/current | Credentials or session | Session or signed-out state | Throttle or expired session |
| AUTH | GET, PATCH /me | Profile fields and revision | Own profile | Protected field |
| WORK | GET, POST /projects and GET, PATCH, DELETE /projects/{p} | Title, state or confirmation | Project or paged list | Stale revision |
| WORK | GET, POST P/saved-items and PATCH, DELETE P/saved-items/{id} | Target, kind, location | Bookmark, paper or output link | Missing target |
| WORK | GET, POST P/notes and PATCH, DELETE P/notes/{id} | Text and optional page | Versioned note | Edit conflict |
| WORK | GET P/history | Cursor and activity type | Ordered events | Invalid cursor |
| SEARCH | GET /papers, /papers/{id}, /papers/{id}/related | Mode, terms, filters, seed | Metadata and provenance | Partial provider response |
| SEARCH | POST P/papers | Candidate identifier | Saved project paper | Ambiguous edition |
| PDF | POST P/documents | One or more PDF parts | Per-item receipts and job IDs | Mixed rejection |
| PDF | GET, DELETE P/documents/{id} and GET P/documents/{id}/content | Version and optional range | State, withdrawal or private PDF | Revoked document |
| ANA | POST P/analyses and GET P/analyses/{id} | Document version and depth | Analysis job or structured fields | Unreadable sections |
| RAG | POST P/indexes | Eligible source versions | Indexing job | Incompatible revision |
| RAG | GET, POST P/chats and GET, POST P/chats/{id}/messages | Selection, question or cursor | Session, turns, grounded answer or job | Unindexed source |
| CMP | POST P/comparisons and GET P/comparisons/{id} | Distinct study revisions | Job or aligned matrix | Duplicate study |
| GAP | POST P/gaps and GET, PATCH P/gaps/{id} | Limitations, scope or review | Tentative questions and evidence | Contradicted inference |
| LIT | POST P/reviews and GET, PATCH P/reviews/{id} | Sources, themes or edits | Revision with claim status | Changed evidence |
| LIT | POST P/citations and PATCH P/citations/{id} | Paper, style and corrections | Checked entries | Conflicting identity |
| VIS | POST P/diagrams and GET, PATCH P/diagrams/{id} | Method and view | Reviewed graph revision | Unknown step |
| PRES | POST P/presentations and GET, PATCH P/presentations/{id} | Paper, theme and count | Outline and slide revision | Layout conflict |
| VIDEO | POST P/video-jobs and GET P/video-jobs | Topic or PDF and settings, or filter | Job receipt or history | Unsupported combination |
| VIDEO | GET, PATCH P/video-jobs/{id} | Review state, script or scenes | Stage and manifest revision | Approval invalidated |
| VIDEO | POST P/video-jobs/{id}/render | Approved manifest and request key | Render receipt | Budget or asset failure |
| VIDEO | GET P/videos/{id}/preview and GET P/videos/{id}/download | Video revision | Authorized stream or file | Unpublished media |
| Shared | GET P/jobs/{id} and POST P/jobs/{id}/retry | Job identity, expected attempt | Progress or retry receipt | Already complete |
| Shared | POST P/exports and GET P/exports/{id} | Target revision, type and format | Receipt or report, review, BibTeX, diagram or PPTX | Unverified source |

## Private contracts

The backend would issue task-scoped extraction, indexing, retrieval and generation requests. Processors would acknowledge a lease and report a stage or completion using a job ID, attempt number and expected input revision. These operations are unavailable to browser clients. Store an artifact handle instead of embedding binary content in the completion message.
