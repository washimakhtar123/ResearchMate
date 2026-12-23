# Figure 1 — System architecture

**Proposed design.** Processing boundaries and private stores for a single research project.

```mermaid
flowchart LR
    UI[React client] --> API[Node and Express API]
    API --> DB[(MongoDB)]
    API --> F[(Private files)]
    API --> C[Discovery adapters]
    API --> AI[Python AI service]
    API --> Q[Redis and BullMQ]
    Q --> D[Document worker]
    D --> AI
    AI --> V[(FAISS indexes)]
    AI --> M[Model adapter]
    Q --> W[Video worker]
    W --> S[Speech and visual adapters]
    W --> F
    Q --> E[Export worker]
    E --> F
    D --> F
    W --> API
    E --> API
```

## Interpretation

The API owns admission and publication. Separate queues let long renders wait independently of PDF work. Only authorized task inputs travel to external processors.

[Figure register](../17-thesis/figure-register.md)
