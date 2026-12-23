# Proposed security boundaries

| Boundary | Principal risk | Design control | Later evidence |
| --- | --- | --- | --- |
| Public identity routes | Account enumeration and session reuse | Neutral recovery replies, rate limits, password hashing, rotating server-side sessions, protected cookies and request forgery checks | Expiry, replay and recovery cases |
| Project API | Identifier substitution | Owner and parent checks on every read, edit, job, export and download | Paired-account matrix |
| Upload and rendering | Unsafe input, resource exhaustion | Quarantine, type and parser checks, isolated workers, bounded resources and no arbitrary external asset fetches | Rejected fixtures and resource logs |
| AI context | Untrusted document instructions or private text leakage | Restrict source set before retrieval, disable document-directed actions, filter provider payload and verify returned locators | Mixed-owner and misleading-text fixtures |
| Private services | Excess privileges | Authenticate workers, scope grants to task and revision, limit network paths and isolate secrets | Denied stale and wrong-purpose requests |
| Stored material | Exposure after withdrawal | Private objects, mediated access, protected transport and storage, revocation plus purge ledger | Revocation and restore drills |

These controls are proposals pending implementation and review. Keep identifiers pseudonymous in operational logs. Never store credentials, entire prompts, private files or access URLs in diagnostics. Treat deletion and restoration as authorization events.
