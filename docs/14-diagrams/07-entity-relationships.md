# Figure 7 — Entity relationships

**Proposed design.** Principal entities, parentage and many-to-many evidence reuse.

```mermaid
erDiagram
    Users ||--o{ ResearchProjects : owns
    Users ||--o{ Sessions : holds
    ResearchProjects ||--o{ ResearchPapers : saves
    ResearchProjects ||--o{ Documents : contains
    ResearchPapers o|--o{ Documents : identifies
    Documents ||--o{ DocumentChunks : contains
    DocumentChunks ||--o{ Embeddings : maps
    Documents ||--o{ ResearchAnalyses : informs
    ResearchProjects ||--o{ ChatSessions : groups
    ChatSessions ||--o{ Messages : orders
    Messages }o--o{ DocumentChunks : cites
    ResearchAnalyses }o--o{ Comparisons : informs
    Comparisons o|--o{ ResearchGaps : suggests
    ResearchProjects ||--o{ ResearchGaps : scopes
    ResearchProjects ||--o{ LiteratureReviews : stores
    ResearchPapers ||--o{ Citations : identifies
    LiteratureReviews }o--o{ Citations : uses
    ResearchProjects ||--o{ Diagrams : owns
    ResearchProjects ||--o{ Presentations : owns
    ResearchProjects ||--o{ Jobs : requests
    Jobs ||--o| VideoJobs : specializes
    VideoJobs ||--o{ GeneratedVideos : produces
    ResearchProjects ||--o{ SavedItems : organizes
    ResearchProjects ||--o{ Notes : contains
    ResearchProjects ||--o{ ActivityEvents : records
```

## Interpretation

Optional links allow an uploaded PDF without a catalogue entry and a failed render without a video. Operational records and fields are detailed in the data dictionary. Cross-project edges are forbidden.

[Figure register](../17-thesis/figure-register.md)
