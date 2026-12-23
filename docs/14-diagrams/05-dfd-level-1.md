# Figure 5 — Data flow, level 1

**Proposed design.** Decomposition into access, discovery, ingestion, research and production.

```mermaid
flowchart LR
    U[Reader] -->|Credentials and choices| A([1 Manage access and projects])
    A -->|Notices| M[Mail service]
    A <-->|Owner and project records| S[(D1 Projects)]
    U -->|Query| B([2 Discover studies])
    B <-->|Query and paper records| C[Catalogue]
    B -->|Saved records| S
    B -->|Records| U
    A -->|Authorized scope| D([3 Process documents])
    U -->|PDF| D
    D -->|Receipt and status| U
    D -->|Original and page text| F[(D2 Documents)]
    D -->|Chunks and vectors| V[(D3 Evidence)]
    U -->|Questions and selections| R([4 Analyze and synthesize])
    S -->|Allowed sources| R
    V -->|Relevant spans| R
    F -->|Page content| R
    R <-->|Passages and drafts| P[AI and media providers]
    R -->|Evidence| U
    R -->|Reviewed content| G([5 Produce outputs])
    G <-->|Briefs and assets| P
    G -->|Artifacts| O[(D4 Outputs)]
    G -->|Status and outputs| U
```

## Interpretation

Cylinders denote logical stores. Process 3 receives a PDF and access scope, emits a receipt and updates the document and evidence stores. Level 2 expands only that process.

[Figure register](../17-thesis/figure-register.md)
