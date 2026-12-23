# Figure 14 — Deployment architecture

**Proposed design.** Candidate placement of the web entry point, private services and durable storage.

```mermaid
flowchart TB
    B[Browser] -->|HTTPS| G[Web entry and static client]
    subgraph PrivateServices
        API[Application API]
        AI[AI service]
        Q[Job broker]
        W[Document and export workers]
        R[Media worker]
    end
    subgraph PrivateStorage
        DB[(Metadata)]
        O[(Files and media)]
        V[(Index partitions)]
    end
    G --> API
    API --> DB
    API --> O
    API --> Q
    Q --> W
    Q --> R
    W --> AI
    API --> AI
    AI --> V
    W --> O
    R --> O
    API --> E[Permitted external providers]
    AI --> E
    R --> E
```

## Interpretation

Boxes express isolation boundaries. The number of machines, cloud vendor and capacity remain undecided. Only the entry point should receive browser traffic.

[Figure register](../17-thesis/figure-register.md)
