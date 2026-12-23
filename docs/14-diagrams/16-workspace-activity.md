# Figure 16 — Research workspace activity

**Proposed design.** Reader activity from project selection through saving a checked result.

```mermaid
flowchart TD
    A([Sign in]) --> B[Open or create project]
    B --> C{Choose source}
    C -->|Topic| D[Search and save record]
    C -->|PDF| E[Upload and check status]
    D --> F{Need full text?}
    F -->|Yes| E
    F -->|No| G[Save notes or bookmark]
    E --> H{Readable source?}
    H -->|No| I[Review warning or replace file]
    I --> C
    H -->|Yes| J[Analyze, ask or compare]
    J --> K[Check supporting passages]
    K --> L[Save draft or request output]
    G --> M[Reopen project history]
    L --> M
    M --> N([Leave workspace])
```

## Interpretation

A reader can stop after saving metadata. Document-dependent work must wait for a readable source. A pending render can be reopened from history.

[Figure register](../17-thesis/figure-register.md)
