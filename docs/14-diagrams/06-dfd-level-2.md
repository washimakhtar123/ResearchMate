# Figure 6 — Data flow, level 2 for document processing

**Proposed design.** Data transformations within process 3 from file receipt to index publication.

```mermaid
flowchart LR
    U[Reader] -->|PDF| A([3.1 Validate])
    P[1 Manage access and projects] -->|Authorized scope| A
    A -->|Receipt or rejection| U
    A -->|Validated original| D[(D2 Documents)]
    A -->|Versioned file| B([3.2 Extract pages])
    B -->|Page text| D
    B -->|Blocks and labels| C([3.3 Map sections])
    C -->|Anchored spans| E([3.4 Chunk text])
    E -->|Chunks| V[(D3 Evidence)]
    E -->|Eligible spans| F([3.5 Embed and index])
    F -->|Vectors and manifest| V
    B -->|Extraction status| U
    F -->|Index status| U
```

## Interpretation

A rejected file returns a reason. An accepted document may become readable before the vector index is ready. Status must identify the latest completed step.

[Figure register](../17-thesis/figure-register.md)
