# Figure 10 — Retrieval chat sequence

**Proposed design.** Scoped retrieval, generation, validation and abstention.

```mermaid
sequenceDiagram
    actor Reader
    participant API
    participant AI
    participant Index
    participant Model
    Reader->>API: Ask within selected versions
    API->>API: Resolve owner and current scope
    API->>AI: Question and permitted handles
    AI->>Index: Search private partitions
    Index-->>AI: Candidate passages
    alt Sufficient evidence
        AI->>Model: Send approved evidence bundle
        Model-->>AI: Draft and handles
        AI->>AI: Check support and locators
        AI-->>API: Supported claims or abstention
    else Inadequate support
        AI-->>API: Evidence insufficient
    end
    API->>API: Recheck scope and store turn
    API-->>Reader: Answer with links or coverage notice
```

## Interpretation

Both weak retrieval and an unsupported draft require explicit handling. A provider outage should take the operational error path described in the architecture.

[Figure register](../17-thesis/figure-register.md)
