# External provider evaluation plan

These are candidates from the project brief. Each row defines a question for future verification. No entitlement, endpoint, commercial term, current capability or service selection is asserted.

| Candidate | Proposed use | Evaluation question | Possible advantage if confirmed | Risk and fallback |
| --- | --- | --- | --- | --- |
| OpenAlex | Broad topic discovery | How many relevant, distinct editions survive normalization? | Shared source for mixed subjects | Ambiguous matches require manual review or another adapter |
| Semantic Scholar | Related-paper exploration | Can related candidates be traced to a clear basis? | More paths from a seed | Opaque ordering would require labelled keyword overlap |
| Crossref | Bibliographic reconciliation | Do submitted identifiers match title and author fixtures? | Fewer manual identity checks | Conflicts require source inspection |
| arXiv | Preprint discovery | Are revision and publication status distinguishable? | Earlier manuscript candidates | Duplicate editions require explicit linking |
| Gemini API | Constrained text generation | Which evidence and structured output checks succeed on cleared fixtures? | One drafting adapter across tasks | Unsupported claims or privacy issues require reviewed extraction or another model |
| Mail, voice and visual services | Delivery and media assets | Are consent, allowed reuse, retention and expected quality acceptable? | Less local infrastructure | Provide manual review, schematic assets or pause unsupported tasks |

Before selecting a provider, verify current documentation, credentials, allowed storage and redistribution, payload terms, quotas and unit costs. Record the review date and evidence. With permitted examples compare coverage, missing fields, duplicates, latency, outages, cost per completed task and deletion behavior. Treat unacceptable rights or privacy conditions as exclusion criteria. Leave unknown values blank and explain them. See [open questions](../../OPEN_QUESTIONS.md).
