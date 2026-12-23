# Figure 17 — Project development Gantt chart

**Proposed design.** Relative effort and dependency order for all nineteen phases.

```mermaid
gantt
    title Relative project effort
    dateFormat YYYY-MM-DD
    axisFormat %j
    section Foundations
    P0 Planning :p0, 2001-01-01, 5d
    P1 Setup :p1, after p0, 3d
    P2 UI foundation :p2, after p1, 5d
    P3 Accounts :p3, after p2, 5d
    P4 Workspace :p4, after p3, 4d
    section Research
    P5 Discovery :p5, after p4, 5d
    P6 PDF processing :p6, after p5, 8d
    P7 Analysis :p7, after p6, 6d
    P8 Retrieval chat :p8, after p7, 9d
    P9 Comparison :p9, after p8, 5d
    P10 Gap suggestions :p10, after p9, 4d
    P11 Literature review :p11, after p10, 6d
    section Teaching
    P12 Diagrams :p12, after p11, 5d
    P13 Presentations :p13, after p12, 6d
    P14 Video production :p14, after p13, 12d
    section Completion
    P15 Integration :p15, after p14, 6d
    P16 Evaluation :p16, after p15, 9d
    P17 Deployment :p17, after p16, 4d
    P18 Thesis and viva :p18, after p17, 7d
```

## Interpretation

The date 2001-01-01 is a synthetic axis origin required for this chart. Each plotted day represents one relative effort unit. The 114 units illustrate sequence only. No dates represent actual work, academic deadlines or a delivery forecast.

[Figure register](../17-thesis/figure-register.md)
