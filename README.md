# ResearchMate – Intelligent Research & Knowledge Discovery Platform

**MCA Major Project · Semester IV · Phase 0 documentation baseline**

ResearchMate is a proposed private workspace for students, researchers, teachers and academic professionals. The aim is to help a reader find a study, understand its methods, compare evidence and explain findings to others.

## Problem and proposed solution
When a reader copies a finding from a PDF into notes, a review and finally a slide, the experimental conditions and page reference can disappear. ResearchMate would carry those references through each step. A reader could inspect a cited page, question an unsupported inference and revise a draft before generating educational material.

The flagship feature would transform a topic or PDF into an explanatory video with reviewed narration, visuals and subtitles. Video uploads and analysis of existing videos are excluded. Research gaps remain suggestions requiring wider verification.

## Core scope and roadmap
Phase 0 covers planning. Phases 1–2 would establish the environment and interface. Phases 3–14 cover the modules below. Phases 15–18 would integrate, evaluate, deploy and complete the thesis and viva preparation.

| Phase | Proposed module | User goal |
| --- | --- | --- |
| 3 | Authentication and User Management | recover access without exposing another account |
| 4 | Research Workspace | resume reading with notes and sources intact |
| 5 | Research Paper Discovery | screen records before obtaining a PDF |
| 6 | PDF Upload and Document Processing | check extracted text against original pages |
| 7 | AI Research Paper Analyzer | understand a study at two levels of detail |
| 8 | RAG-Based Research Chatbot | ask questions across only my selected papers |
| 9 | Multiple Research Paper Comparison | identify meaningful differences between methods |
| 10 | Research Gap Finder | derive questions worth checking against other studies |
| 11 | Literature Review and Citation Generator | revise a source-linked synthesis and export references |
| 12 | AI Methodology Visualizer | explain a workflow with a checkable diagram |
| 13 | AI Presentation Generator | prepare an editable deck from reviewed material |
| 14 | AI Research Video Generator | turn a topic or PDF into a verifiable lesson |

## Proposed architecture and technology
A React, TypeScript and Vite client would call an Express REST API on Node.js. MongoDB and Mongoose would manage project metadata. Private file storage would hold originals and exports. A Python and FastAPI service would coordinate PyMuPDF extraction, Sentence Transformers, FAISS retrieval and a candidate Gemini adapter. Redis and BullMQ would dispatch background work. Visual and speech services would provide scene assets for Remotion composition and FFmpeg encoding.

Review the [full stack and alternatives](docs/20-architecture-decisions/technology-options.md), [decisions](DECISIONS.md) and [open questions](OPEN_QUESTIONS.md) before selecting dependencies.

## Repository structure
The reserved service folders are `frontend/`, `backend/`, `ai-service/` and `video-service/`. Common contracts, verification, tooling and deployment are reserved under `shared/`, `tests/`, `scripts/` and `infrastructure/`. These folders contain tracking placeholders only. Local `reference/` material is private and ignored. The `docs/` tree contains the working academic record.

## Documentation map
| Folder | Start here |
| --- | --- |
| 01-project-overview | [01 project introduction](docs/01-project-overview/01-project-introduction.md) |
| 02-requirements | [SRS](docs/02-requirements/SRS.md) |
| 03-feasibility | [technical feasibility](docs/03-feasibility/technical-feasibility.md) |
| 04-architecture | [system architecture](docs/04-architecture/system-architecture.md) |
| 05-database | [database design](docs/05-database/database-design.md) |
| 06-api | [proposed api endpoints](docs/06-api/proposed-api-endpoints.md) |
| 07-ai-methodology | [rag methodology](docs/07-ai-methodology/rag-methodology.md) |
| 08-video-generation | [video generation overview](docs/08-video-generation/video-generation-overview.md) |
| 09-ui-ux | [interaction plan](docs/09-ui-ux/interaction-plan.md) |
| 10-testing | [verification strategy](docs/10-testing/verification-strategy.md) |
| 11-deployment | [deployment plan](docs/11-deployment/deployment-plan.md) |
| 12-user-manual | [manual outline](docs/12-user-manual/manual-outline.md) |
| 13-research | [review protocol](docs/13-research/review-protocol.md) |
| 14-diagrams | [01 system architecture](docs/14-diagrams/01-system-architecture.md) |
| 15-screenshots | [capture plan](docs/15-screenshots/capture-plan.md) |
| 16-phase-reports | [phase 00 planning report](docs/16-phase-reports/phase-00-planning-report.md) |
| 17-thesis | [thesis master index](docs/17-thesis/thesis-master-index.md) |
| 18-references | [source register](docs/18-references/source-register.md) |
| 19-setup-guides | [setup plan](docs/19-setup-guides/setup-plan.md) |
| 20-architecture-decisions | [technology options](docs/20-architecture-decisions/technology-options.md) |
| templates | [phase report template](docs/templates/phase-report-template.md) |

## Current status and planned setup
[Project status](PROJECT_STATUS.md) · [Full roadmap](ROADMAP.md) · [Change log](CHANGELOG.md) · [Contributor instructions](AGENTS.md)

Phase 0 stops with documentation. No application can be launched yet. To review the project, open the Markdown files directly. During an authorized Phase 1, inspect the Windows environment, select compatible tooling, record PowerShell setup steps and verify a clean start and shutdown. There are no tested installation commands or required API keys at this stage.
