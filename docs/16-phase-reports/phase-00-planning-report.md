# Phase 0 report — Planning and Requirement Analysis

**ResearchMate · MCA Semester IV**  
**Status** — Documentation baseline complete. Phase 1 has not started.

## Objective and activities
Translate the project vision into testable requirements, a feasible design plan and an academic writing structure. Preserve the initial repository and keep all application work outside this phase.

The technical text of the supplied synopsis was reviewed against the expanded brief. The synopsis groups the system into nine broad modules. The brief separately identifies the workspace, PDF processing and visualizer, yielding twelve core families. Project_Discussion.txt contained zero bytes. Both local references remained unchanged. No personal cover details were copied.

The work connects twelve research difficulties to proposed responses, identifies ownership and evidence requirements, compares technology candidates and defines future testing. The flagship lesson workflow separates evidence selection, script, storyboard, images, narration, captions, composition, rendering and distribution. Existing video analysis is excluded.

## Files created
The repository gained **135 Markdown files** comprising seven root documents and 128 files under docs, including this report. The eight empty service and support directories contain only .gitkeep placeholders. One .gitignore completes the total of **144 new files**. A linked inventory follows the assessment.

## Requirement coverage
| Family | Module | Functional requirements | Proposed phase |
| --- | --- | --- | --- |
| AUTH | Authentication and User Management | 7 | 3 |
| WORK | Research Workspace | 5 | 4 |
| SEARCH | Research Paper Discovery | 5 | 5 |
| PDF | PDF Upload and Document Processing | 5 | 6 |
| ANA | AI Research Paper Analyzer | 5 | 7 |
| RAG | RAG-Based Research Chatbot | 5 | 8 |
| CMP | Multiple Research Paper Comparison | 4 | 9 |
| GAP | Research Gap Finder | 3 | 10 |
| LIT | Literature Review and Citation Generator | 4 | 11 |
| VIS | AI Methodology Visualizer | 3 | 12 |
| PRES | AI Presentation Generator | 3 | 13 |
| VIDEO | AI Research Video Generator | 11 | 14 |

The SRS contains 60 functional requirements, 60 proposed acceptance criteria and 15 measurable quality requirements. Twelve stories and twelve use cases provide context. Every requirement has a planned verification reference. Implementation and observed verification evidence remain pending.

## Diagrams created
The figure register lists 17 editable sources. Ten Mermaid flowcharts cover the system, context, three data-flow levels, comparison, gaps, video, deployment and workspace activity. Three Mermaid sequence diagrams cover authentication, PDF processing and retrieval chat. A Mermaid ER model and Gantt chart complete the 15 Mermaid sources. The use-case and component specifications use PlantUML for UML notation.

## Validation methods and results
| Check | Result and limits |
| --- | --- |
| Inventory | Compared the requested filenames and working-tree contents with the planned paths. All requested folders and records are present, including 14 chapter files and 13 templates |
| Internal links | Resolved all relative Markdown destinations against the file inventory. No unresolved targets |
| Requirements | Checked the ID sets, field presence, module counts, acceptance IDs, proposed test IDs and traceability rows. The 75 primary identifiers are unique |
| Roadmap | Checked 19 ordered phases, planning fields, all 12 functional phase assignments and the Gantt effort sequence |
| Thesis | Summed the 17 allocations to 200 planned pages. This is a budget for the final thesis |
| Diagrams | Checked source fences, figure numbers, flowchart nodes and edges, sequence participants and blocks, ER relation patterns, UML aliases and delimiters, and Gantt dependencies. No obvious structural errors detected. No Mermaid or PlantUML CLI was available on the command path. No renderer or full language parser was run |
| Confidentiality | Inspected generated text for private paths, identity details and common credential patterns. No matches indicating exposed private data. Checked ignored reference, upload, vector, media and environment paths and the .env.example exception |
| Evidence integrity | Reviewed wording and searched for implementation and result claims. Targets, examples and plans are labelled. No fabricated test results, measured performance, academic sources or screenshots were identified |
| Preservation and Git | Compared reference file hashes before and after. Reviewed Git status and the file inventory. New files are unstaged. No application sources, manifests, dependency installs, runtime setup or service initialization were introduced |

These are documentation checks. They establish neither application correctness nor provider feasibility. The privacy review covers generated files and common patterns. It cannot guarantee detection of every possible secret.

## Decisions, risks and limitations
The stack, hosts, service providers, budget, workload limits, language combinations and retention windows remain proposed. Confirm university formatting, submission timing, team capacity, available hardware, research permissions and evaluation data. The open questions log records the decision points.

The principal delivery risks are overextended scope, PDF layout loss, unsupported claims, citation mismatches, misleading gap suggestions, unauthorized access, unplanned provider expense and render capacity. The risk register records mitigations and fallback plans. Literature research and empirical evaluation are pending. Diagrams still require visual inspection in compatible renderers.

## Phase 1 prerequisites and stop point
The planning material is ready to guide setup after an explicit Phase 1 request. Read AGENTS.md, PROJECT_STATUS.md and ROADMAP.md together. Inspect the workstation and permissions, agree compatible runtime and package-manager choices and plan a credential-free setup check. Resolve provider and corpus decisions before the phases that use them. No live services are needed to review these documents.

## File inventory

The following list also serves as a navigation index. The non-document files are .gitignore and one .gitkeep in each of frontend, backend, ai-service, video-service, shared, tests, scripts and infrastructure.

### Repository root

- [AGENTS.md](../../AGENTS.md)
- [CHANGELOG.md](../../CHANGELOG.md)
- [DECISIONS.md](../../DECISIONS.md)
- [OPEN_QUESTIONS.md](../../OPEN_QUESTIONS.md)
- [PROJECT_STATUS.md](../../PROJECT_STATUS.md)
- [README.md](../../README.md)
- [ROADMAP.md](../../ROADMAP.md)

### 01-project-overview

- [01-project-introduction.md](../01-project-overview/01-project-introduction.md)
- [02-project-abstract.md](../01-project-overview/02-project-abstract.md)
- [03-problem-statement.md](../01-project-overview/03-problem-statement.md)
- [04-project-objectives.md](../01-project-overview/04-project-objectives.md)
- [05-project-scope.md](../01-project-overview/05-project-scope.md)
- [06-existing-system.md](../01-project-overview/06-existing-system.md)
- [07-proposed-system.md](../01-project-overview/07-proposed-system.md)
- [08-project-advantages.md](../01-project-overview/08-project-advantages.md)
- [09-project-limitations.md](../01-project-overview/09-project-limitations.md)
- [10-target-users.md](../01-project-overview/10-target-users.md)
- [11-problem-solution-mapping.md](../01-project-overview/11-problem-solution-mapping.md)

### 02-requirements

- [SRS.md](../02-requirements/SRS.md)
- [acceptance-criteria.md](../02-requirements/acceptance-criteria.md)
- [business-rules.md](../02-requirements/business-rules.md)
- [functional-requirements.md](../02-requirements/functional-requirements.md)
- [non-functional-requirements.md](../02-requirements/non-functional-requirements.md)
- [requirements-traceability-matrix.md](../02-requirements/requirements-traceability-matrix.md)
- [use-cases.md](../02-requirements/use-cases.md)
- [user-stories.md](../02-requirements/user-stories.md)

### 03-feasibility

- [economic-feasibility.md](../03-feasibility/economic-feasibility.md)
- [legal-and-ethical-considerations.md](../03-feasibility/legal-and-ethical-considerations.md)
- [operational-feasibility.md](../03-feasibility/operational-feasibility.md)
- [resource-requirements.md](../03-feasibility/resource-requirements.md)
- [risk-assessment.md](../03-feasibility/risk-assessment.md)
- [schedule-feasibility.md](../03-feasibility/schedule-feasibility.md)
- [technical-feasibility.md](../03-feasibility/technical-feasibility.md)

### 04-architecture

- [ai-service-architecture.md](../04-architecture/ai-service-architecture.md)
- [backend-architecture.md](../04-architecture/backend-architecture.md)
- [background-job-architecture.md](../04-architecture/background-job-architecture.md)
- [data-flow.md](../04-architecture/data-flow.md)
- [error-handling-strategy.md](../04-architecture/error-handling-strategy.md)
- [frontend-architecture.md](../04-architecture/frontend-architecture.md)
- [security-architecture.md](../04-architecture/security-architecture.md)
- [service-communication.md](../04-architecture/service-communication.md)
- [system-architecture.md](../04-architecture/system-architecture.md)
- [video-service-architecture.md](../04-architecture/video-service-architecture.md)

### 05-database

- [collection-relationships.md](../05-database/collection-relationships.md)
- [conceptual-data-model.md](../05-database/conceptual-data-model.md)
- [data-dictionary.md](../05-database/data-dictionary.md)
- [database-design.md](../05-database/database-design.md)
- [file-storage-strategy.md](../05-database/file-storage-strategy.md)
- [vector-storage-design.md](../05-database/vector-storage-design.md)

### 06-api

- [api-design-principles.md](../06-api/api-design-principles.md)
- [external-api-evaluation.md](../06-api/external-api-evaluation.md)
- [proposed-api-endpoints.md](../06-api/proposed-api-endpoints.md)

### 07-ai-methodology

- [ai-evaluation-plan.md](../07-ai-methodology/ai-evaluation-plan.md)
- [ai-processing-overview.md](../07-ai-methodology/ai-processing-overview.md)
- [citation-validation.md](../07-ai-methodology/citation-validation.md)
- [document-chunking.md](../07-ai-methodology/document-chunking.md)
- [embedding-generation.md](../07-ai-methodology/embedding-generation.md)
- [paper-comparison-methodology.md](../07-ai-methodology/paper-comparison-methodology.md)
- [pdf-processing-pipeline.md](../07-ai-methodology/pdf-processing-pipeline.md)
- [rag-methodology.md](../07-ai-methodology/rag-methodology.md)
- [research-gap-methodology.md](../07-ai-methodology/research-gap-methodology.md)
- [research-paper-analysis.md](../07-ai-methodology/research-paper-analysis.md)
- [semantic-search.md](../07-ai-methodology/semantic-search.md)

### 08-video-generation

- [rendering-pipeline.md](../08-video-generation/rendering-pipeline.md)
- [script-generation.md](../08-video-generation/script-generation.md)
- [storyboard-planning.md](../08-video-generation/storyboard-planning.md)
- [subtitle-generation.md](../08-video-generation/subtitle-generation.md)
- [video-generation-overview.md](../08-video-generation/video-generation-overview.md)
- [video-generation-risks.md](../08-video-generation/video-generation-risks.md)
- [visual-generation.md](../08-video-generation/visual-generation.md)
- [voice-generation.md](../08-video-generation/voice-generation.md)

### 09-ui-ux

- [interaction-plan.md](../09-ui-ux/interaction-plan.md)

### 10-testing

- [verification-strategy.md](../10-testing/verification-strategy.md)

### 11-deployment

- [deployment-plan.md](../11-deployment/deployment-plan.md)

### 12-user-manual

- [manual-outline.md](../12-user-manual/manual-outline.md)

### 13-research

- [review-protocol.md](../13-research/review-protocol.md)

### 14-diagrams

- [01-system-architecture.md](../14-diagrams/01-system-architecture.md)
- [02-system-context.md](../14-diagrams/02-system-context.md)
- [03-use-cases.md](../14-diagrams/03-use-cases.md)
- [04-dfd-level-0.md](../14-diagrams/04-dfd-level-0.md)
- [05-dfd-level-1.md](../14-diagrams/05-dfd-level-1.md)
- [06-dfd-level-2.md](../14-diagrams/06-dfd-level-2.md)
- [07-entity-relationships.md](../14-diagrams/07-entity-relationships.md)
- [08-authentication.md](../14-diagrams/08-authentication.md)
- [09-pdf-processing.md](../14-diagrams/09-pdf-processing.md)
- [10-rag-chat.md](../14-diagrams/10-rag-chat.md)
- [11-comparison.md](../14-diagrams/11-comparison.md)
- [12-gap-analysis.md](../14-diagrams/12-gap-analysis.md)
- [13-video-pipeline.md](../14-diagrams/13-video-pipeline.md)
- [14-deployment.md](../14-diagrams/14-deployment.md)
- [15-components.md](../14-diagrams/15-components.md)
- [16-workspace-activity.md](../14-diagrams/16-workspace-activity.md)
- [17-development-gantt.md](../14-diagrams/17-development-gantt.md)

### 15-screenshots

- [capture-plan.md](../15-screenshots/capture-plan.md)

### 16-phase-reports

This planning report is the phase record.

### 17-thesis

- [00-preliminary-pages.md](../17-thesis/00-preliminary-pages.md)
- [01-introduction.md](../17-thesis/01-introduction.md)
- [02-literature-review.md](../17-thesis/02-literature-review.md)
- [03-problem-statement-and-existing-system.md](../17-thesis/03-problem-statement-and-existing-system.md)
- [04-requirements-and-feasibility.md](../17-thesis/04-requirements-and-feasibility.md)
- [05-system-architecture-and-design.md](../17-thesis/05-system-architecture-and-design.md)
- [06-database-design.md](../17-thesis/06-database-design.md)
- [07-technology-stack.md](../17-thesis/07-technology-stack.md)
- [08-ai-and-rag-methodology.md](../17-thesis/08-ai-and-rag-methodology.md)
- [09-module-implementation.md](../17-thesis/09-module-implementation.md)
- [10-ai-video-generation.md](../17-thesis/10-ai-video-generation.md)
- [11-testing-and-validation.md](../17-thesis/11-testing-and-validation.md)
- [12-results-and-performance-analysis.md](../17-thesis/12-results-and-performance-analysis.md)
- [13-deployment-and-user-manual.md](../17-thesis/13-deployment-and-user-manual.md)
- [14-conclusion-and-future-scope.md](../17-thesis/14-conclusion-and-future-scope.md)
- [15-references.md](../17-thesis/15-references.md)
- [16-appendix.md](../17-thesis/16-appendix.md)
- [abbreviations.md](../17-thesis/abbreviations.md)
- [chapter-document-mapping.md](../17-thesis/chapter-document-mapping.md)
- [figure-register.md](../17-thesis/figure-register.md)
- [formatting-guidelines.md](../17-thesis/formatting-guidelines.md)
- [table-register.md](../17-thesis/table-register.md)
- [thesis-master-index.md](../17-thesis/thesis-master-index.md)
- [thesis-progress-tracker.md](../17-thesis/thesis-progress-tracker.md)

### 18-references

- [source-register.md](../18-references/source-register.md)

### 19-setup-guides

- [setup-plan.md](../19-setup-guides/setup-plan.md)

### 20-architecture-decisions

- [technology-options.md](../20-architecture-decisions/technology-options.md)

### templates

- [api-documentation-template.md](../templates/api-documentation-template.md)
- [architecture-decision-template.md](../templates/architecture-decision-template.md)
- [bug-report-template.md](../templates/bug-report-template.md)
- [database-change-template.md](../templates/database-change-template.md)
- [evaluation-results-template.md](../templates/evaluation-results-template.md)
- [implementation-report-template.md](../templates/implementation-report-template.md)
- [library-documentation-template.md](../templates/library-documentation-template.md)
- [phase-report-template.md](../templates/phase-report-template.md)
- [research-paper-review-template.md](../templates/research-paper-review-template.md)
- [screenshot-register-template.md](../templates/screenshot-register-template.md)
- [setup-guide-template.md](../templates/setup-guide-template.md)
- [test-case-template.md](../templates/test-case-template.md)
- [viva-questions-template.md](../templates/viva-questions-template.md)
