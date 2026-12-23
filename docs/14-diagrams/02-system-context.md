# Figure 2 — System context

**Proposed design.** ResearchMate in relation to its users and external services.

```mermaid
flowchart LR
    U[Students and researchers] -->|Topics and papers| R[ResearchMate]
    T[Teachers and academic professionals] -->|Teaching briefs| R
    R -->|Evidence and drafts| U
    R -->|Slides and lessons| T
    R <-->|Search terms and records| C[Scholarly catalogues]
    R <-->|Approved context and drafts| L[Language provider]
    R <-->|Scene briefs and assets| A[Media providers]
    R -->|Account notices| E[Mail service]
```

## Interpretation

Students, researchers and educators use the same owner boundary. Catalogue permissions and processing terms are separate dependencies.

[Figure register](../17-thesis/figure-register.md)
