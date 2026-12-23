# Figure 15 — Component diagram

**Proposed design.** UML view of application components and their dependencies.

```plantuml
@startuml
component "Browser workspace" as UI
component "REST boundary" as API
component "Access policy" as Auth
component "Project coordinator" as Core
component "Catalogue adapter" as Discovery
component "Evidence service" as AI
component "Dispatch and leases" as Jobs
component "Media assembler" as Video
component "Document exporters" as Exporter
component "Artifact repository" as Files
interface "Evidence requests" as Evidence
interface "Private assets" as Assets
UI --> API
API --> Auth
API --> Core
Core --> Discovery
Core --> Evidence
AI ..|> Evidence
Core --> Jobs
Jobs --> Video
Jobs --> Exporter
Video --> Assets
Exporter --> Assets
Files ..|> Assets
@enduml
```

## Interpretation

The application coordinator depends on interfaces for evidence, jobs and artifacts. Alternative adapters can be evaluated without changing the client contract. This source uses PlantUML component notation.

[Figure register](../17-thesis/figure-register.md)
