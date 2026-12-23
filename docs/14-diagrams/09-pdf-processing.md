# Figure 9 — PDF processing sequence

**Proposed design.** Independent receipt and completion for each uploaded document.

```mermaid
sequenceDiagram
    actor Reader
    participant API
    participant Files
    participant Jobs
    participant Processor
    loop Each file
        Reader->>API: Submit private PDF
        API->>API: Check owner and file limits
        alt Eligible
            API->>Files: Stage validated version
            API->>Jobs: Record intent and dispatch
            API-->>Reader: Return job ID
            Jobs->>Processor: Lease task
            Processor->>Files: Read granted version
            Processor->>Processor: Map pages and build chunks
            Processor->>API: Report extraction coverage
            opt Readable spans
                Processor->>Processor: Embed and stage index
                Processor->>API: Publish compatible manifest
            end
            Reader->>API: Read status
            API-->>Reader: Page and index states
        else Rejected
            API-->>Reader: File-specific reason
        end
    end
```

## Interpretation

An accepted file obtains a durable job identity. A failed item need not invalidate other items. The reader can poll after leaving the upload view.

[Figure register](../17-thesis/figure-register.md)
