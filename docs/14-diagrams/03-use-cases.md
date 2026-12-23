# Figure 3 — Use cases

**Proposed design.** User goals inside the proposed application boundary.

```plantuml
@startuml
left to right direction
actor Applicant
actor Reader
actor Catalogue
actor "Media provider" as Media
rectangle ResearchMate {
  usecase "Manage account" as Auth
  usecase "Organize workspace" as Work
  usecase "Find papers" as Find
  usecase "Upload and inspect PDF" as PDF
  usecase "Analyze research" as Analyze
  usecase "Ask selected papers" as Ask
  usecase "Compare studies" as Compare
  usecase "Explore possible gaps" as Gap
  usecase "Draft review and citations" as Review
  usecase "Visualize method" as Diagram
  usecase "Prepare presentation" as Deck
  usecase "Create lesson video" as Video
  usecase "Check source evidence" as Check
}
Applicant -- Auth
Reader -- Auth
Reader -- Work
Reader -- Find
Reader -- PDF
Reader -- Analyze
Reader -- Ask
Reader -- Compare
Reader -- Gap
Reader -- Review
Reader -- Diagram
Reader -- Deck
Reader -- Video
Find -- Catalogue
Video -- Media
Ask ..> Check : <<include>>
Video ..> Check : <<include>>
@enduml
```

## Interpretation

The reader represents any account holder. The include relation makes evidence checking a required part of answering and creating a lesson. The UML source is editable in PlantUML.

[Figure register](../17-thesis/figure-register.md)
