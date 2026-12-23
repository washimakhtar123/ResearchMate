# Figure 4 — Data flow, level 0

**Proposed design.** One system process exchanges information with external entities.

```mermaid
flowchart LR
    U[Reader] -->|Credentials, project choices, PDFs and questions| R([0 ResearchMate])
    R -->|Records, evidence, status and outputs| U
    R -->|Query| C[Catalogue]
    C -->|Paper records| R
    R -->|Approved passages and media briefs| P[AI and media providers]
    P -->|Drafts and assets| R
    R -->|Verification and recovery notices| E[Mail service]
```

## Interpretation

Rectangles denote external parties and the rounded node denotes the entire process. Arrows name data. The next level preserves these exchanges.

[Figure register](../17-thesis/figure-register.md)
