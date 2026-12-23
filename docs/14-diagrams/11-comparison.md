# Figure 11 — Research comparison workflow

**Proposed design.** Compatibility checks before interpreting differences.

```mermaid
flowchart TD
    A[Choose distinct studies] --> B{Two eligible studies?}
    B -->|No| A
    B -->|Yes| C[Align objectives and design]
    C --> D[Bind datasets and units to findings]
    D --> E{Compatible evaluation?}
    E -->|Yes| F[Compare qualified outcomes]
    E -->|No| G[Show separate results with caveats]
    F --> H[Review strengths and limitations]
    G --> H
    H --> I[Export report with evidence]
```

## Interpretation

Different measures may remain visible side by side. The report must preserve reasons for withholding a ranking.

[Figure register](../17-thesis/figure-register.md)
