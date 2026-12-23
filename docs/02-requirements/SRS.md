# Software requirements specification

**ResearchMate · Semester IV · Phase 0 proposal**

## Purpose and users
The application would help students, researchers, teachers and academic professionals move from a topic or permitted PDF to inspectable evidence and teaching material. An account holder acts as owner. External catalogues, mail, language, image and speech providers are supporting systems. No shared project permissions are assumed.

## System boundary
The web client would communicate with an authenticated [REST boundary](../06-api/proposed-api-endpoints.md). Private processing services would read versioned files, produce structured evidence and return job references for long tasks. Network access, provider terms, readable documents and an agreed spending cap are dependencies. No interface is operational.

## Functional baseline

| Module | Family | Requirements | Proposed phase |
| --- | --- | --- | --- |
| Authentication and User Management | FR-AUTH | 7 | 3 |
| Research Workspace | FR-WORK | 5 | 4 |
| Research Paper Discovery | FR-SEARCH | 5 | 5 |
| PDF Upload and Document Processing | FR-PDF | 5 | 6 |
| AI Research Paper Analyzer | FR-ANA | 5 | 7 |
| RAG-Based Research Chatbot | FR-RAG | 5 | 8 |
| Multiple Research Paper Comparison | FR-CMP | 4 | 9 |
| Research Gap Finder | FR-GAP | 3 | 10 |
| Literature Review and Citation Generator | FR-LIT | 4 | 11 |
| AI Methodology Visualizer | FR-VIS | 3 | 12 |
| AI Presentation Generator | FR-PRES | 3 | 13 |
| AI Research Video Generator | FR-VIDEO | 11 | 14 |

The [functional catalogue](functional-requirements.md) and [quality requirements](non-functional-requirements.md) define the proposed obligations. The [business rules](business-rules.md) apply across modules. Eight [future enhancements](../01-project-overview/05-project-scope.md) remain outside acceptance.

## Verification and change control
Use [stories](user-stories.md) and [use cases](use-cases.md) to prepare fixtures. Follow each [criterion](acceptance-criteria.md) through the [matrix](requirements-traceability-matrix.md). A verified entry requires an observed result, environment and retained evidence. Record revisions with rationale, affected IDs, design changes and regression cases. Resolve conflicting targets in the [decision log](../../DECISIONS.md) before changing the baseline.
