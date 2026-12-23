# Figure 13 — AI research video pipeline

**Proposed design.** From a topic or PDF to a private, replayable lesson.

```mermaid
flowchart TD
    T[Topic] --> S[Confirm permitted sources]
    P[PDF] --> D[Extract readable passages]
    D --> C[Identify supported concepts]
    S --> C
    C --> L[Draft and review script]
    U[Language, duration, style and voice] --> L
    L --> B[Storyboard and scene plan]
    B --> V[Visuals and diagrams]
    B --> A[Speech synthesis]
    A --> K[Timed subtitles]
    V --> M[Compose animation and transitions]
    K --> M
    A --> M
    M --> Q[Queue background render]
    Q --> R[Render frames and encode]
    R --> X{Media and rights checks pass?}
    X -->|No| F[Hold for correction]
    X -->|Yes| Y[Private preview]
    Y --> Z[Authorized download]
    Q --> H[Video history]
    F --> H
    Y --> H
```

## Interpretation

The script determines visual intent and spoken text. Actual narration supplies the caption clock. Only a checked composition proceeds to download.

[Figure register](../17-thesis/figure-register.md)
