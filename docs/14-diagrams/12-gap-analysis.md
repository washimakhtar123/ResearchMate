# Figure 12 — Research gap analysis workflow

**Proposed design.** Bounded inference from observed study limitations.

```mermaid
flowchart TD
    A[Collect attributed limitations] --> B[Separate omissions and unreadable material]
    B --> C{Supporting evidence?}
    C -->|No| D[Request more evidence]
    C -->|Yes| E[Search selected studies for counterexamples]
    E --> F{Addressed already?}
    F -->|Yes| G[Narrow or withdraw question]
    F -->|No| H[Suggest tentative topic and search terms]
    H --> I[Reader checks wider literature]
    I --> J[Record review status and remaining uncertainty]
```

## Interpretation

The wider search remains a researcher responsibility. Contrary evidence should narrow or withdraw a candidate even when the original limitation was correctly extracted.

[Figure register](../17-thesis/figure-register.md)
