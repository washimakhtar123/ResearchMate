# ResearchMate development roadmap

**Planning baseline.** Phase 0 covers documentation only. Later phases require a user request. The effort scale uses relative units, with a small setup task estimated at three units. Values compare scope and uncertainty, carry no calendar commitment and include documentation and review. Re-estimate using real capacity and observed progress.

Each phase should close with a status update, changelog entry, affected thesis sections, traceability updates and a report of checks actually performed. [Figure 17](docs/14-diagrams/17-development-gantt.md) uses the same effort weights.

## Phase 0 — Planning and Requirement Analysis

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Define an auditable baseline |
| Scope | Reference review, SRS, designs and thesis plan |
| Prerequisites | Project brief |
| Dependencies | Available reference material |
| Expected deliverables | Documentation tree and Phase 0 report |
| Required technologies (proposed) | Markdown, Mermaid, PlantUML, Git |
| Documentation requirements | Registers, decisions and open issues |
| Testing requirements | Check links, IDs, coverage and repository boundary |
| Risks | Unverified assumptions |
| Completion criteria | Planning deliverables inventoried with limitations recorded |
| Estimated effort | 5 relative units |
| Status | Planning complete within documented limits |

## Phase 1 — Development Environment and Project Setup

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Make local setup reproducible |
| Scope | Toolchain, service skeletons and configuration boundaries |
| Prerequisites | Phase 0 plan and explicit start request |
| Dependencies | Available OS, permissions and runtime choices |
| Expected deliverables | Minimal reproducible development environment |
| Required technologies (proposed) | Git, selected runtimes and package managers |
| Documentation requirements | PowerShell guide, dependency ledger and environment example |
| Testing requirements | Clean setup, start and stop smoke checks |
| Risks | Version conflicts |
| Completion criteria | A second clean setup follows the recorded steps |
| Estimated effort | 3 relative units |
| Status | Planned, not started |

## Phase 2 — UI/UX and Frontend Foundation

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Establish accessible interaction patterns |
| Scope | Navigation, shell, design tokens and representative states |
| Prerequisites | Reproducible setup |
| Dependencies | Route and component conventions |
| Expected deliverables | Responsive shell and reviewable screen states |
| Required technologies (proposed) | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router |
| Documentation requirements | Screen flows and accessibility decisions |
| Testing requirements | Keyboard, focus, resize and component tests |
| Risks | Inconsistent states |
| Completion criteria | Main routes have loading, empty, error and keyboard paths |
| Estimated effort | 5 relative units |
| Status | Planned, not started |

## Phase 3 — Authentication and User Management

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the applicant or account holder to recover access without exposing another account |
| Scope | Register account, Verify email, Sign in, End and expire sessions, Recover password, Edit profile, Isolate accounts |
| Prerequisites | Phase 2 exit reviewed |
| Dependencies | Session store and mail decision |
| Expected deliverables | Account lifecycle and owner policy |
| Required technologies (proposed) | Node.js, Express.js, MongoDB, mail adapter |
| Documentation requirements | Session design and recovery sequence |
| Testing requirements | Run AUTH cases including api and persistence test and two-account authorization suite |
| Risks | Session replay and account disclosure |
| Completion criteria | Demonstrate account lifecycle and owner policy with evidence for all 7 FR-AUTH criteria and applicable quality gates |
| Estimated effort | 5 relative units |
| Status | Planned, not started |

## Phase 4 — Research Workspace

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the project owner to resume reading with notes and sources intact |
| Scope | Manage projects, Save papers and bookmarks, Reopen research history, Manage personal notes, Retain generated outputs |
| Prerequisites | Phase 3 exit reviewed |
| Dependencies | Authenticated identities and ownership queries |
| Expected deliverables | Private project history, bookmarks, notes and saved output links |
| Required technologies (proposed) | React, Express.js, Mongoose |
| Documentation requirements | Ownership map and workspace guide |
| Testing requirements | Run WORK cases including lifecycle test and integration test |
| Risks | Orphaned outputs |
| Completion criteria | Demonstrate private project history, bookmarks, notes and saved output links with evidence for all 5 FR-WORK criteria and applicable quality gates |
| Estimated effort | 4 relative units |
| Status | Planned, not started |

## Phase 5 — Research Paper Discovery

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the reader to screen records before obtaining a PDF |
| Scope | Search by topic or keywords, Inspect bibliographic metadata, Filter results, Discover related studies, Save discovery result |
| Prerequisites | Phase 4 exit reviewed |
| Dependencies | Permitted catalogue and request budget |
| Expected deliverables | Filtered search, related items and paper records |
| Required technologies (proposed) | REST discovery adapter, TanStack Query |
| Documentation requirements | Provider comparison and field mapping |
| Testing requirements | Run SEARCH cases including adapter fixture test and cross-module test |
| Risks | Duplicate editions |
| Completion criteria | Demonstrate filtered search, related items and paper records with evidence for all 5 FR-SEARCH criteria and applicable quality gates |
| Estimated effort | 5 relative units |
| Status | Planned, not started |

## Phase 6 — PDF Upload and Document Processing

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the document owner to check extracted text against original pages |
| Scope | Accept single and batch uploads, Extract page text, Identify metadata and sections, Chunk documents, View original PDF |
| Prerequisites | Phase 5 exit reviewed |
| Dependencies | Private storage, parser limits and job dispatch |
| Expected deliverables | Validated uploads, page viewer and chunk manifest |
| Required technologies (proposed) | PyMuPDF, FastAPI, queue, private storage |
| Documentation requirements | Page locator rules and extraction examples |
| Testing requirements | Run PDF cases including upload boundary tests and browser navigation test |
| Risks | Reading order loss |
| Completion criteria | Demonstrate validated uploads, page viewer and chunk manifest with evidence for all 5 FR-PDF criteria and applicable quality gates |
| Estimated effort | 8 relative units |
| Status | Planned, not started |

## Phase 7 — AI Research Paper Analyzer

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the student to understand a study at two levels of detail |
| Scope | Summarize at two depths, Extract purpose, Explain study design, Report findings and boundaries, Explain key terms |
| Prerequisites | Phase 6 exit reviewed |
| Dependencies | Readable versions and approved model path |
| Expected deliverables | Two-depth summaries and evidence-linked study fields |
| Required technologies (proposed) | Python, Gemini candidate, Pydantic |
| Documentation requirements | Analysis schema and human review rubric |
| Testing requirements | Run ANA cases including rubric review and human comprehension rubric |
| Risks | Unsupported interpretation |
| Completion criteria | Demonstrate two-depth summaries and evidence-linked study fields with evidence for all 5 FR-ANA criteria and applicable quality gates |
| Estimated effort | 6 relative units |
| Status | Planned, not started |

## Phase 8 — RAG-Based Research Chatbot

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the reader to ask questions across only my selected papers |
| Scope | Index evidence, Retrieve relevant context, Answer with citations, Abstain on weak evidence, Persist multi-document chat |
| Prerequisites | Phase 7 exit reviewed |
| Dependencies | Versioned chunks and embedding policy |
| Expected deliverables | Private index and attributable chat turns |
| Required technologies (proposed) | Sentence Transformers, FAISS, LangChain candidate |
| Documentation requirements | Retrieval settings and annotated questions |
| Testing requirements | Run RAG cases including index consistency test and conversation replay test |
| Risks | Evidence from an excluded paper |
| Completion criteria | Demonstrate private index and attributable chat turns with evidence for all 5 FR-RAG criteria and applicable quality gates |
| Estimated effort | 9 relative units |
| Status | Planned, not started |

## Phase 9 — Multiple Research Paper Comparison

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the researcher to identify meaningful differences between methods |
| Scope | Select studies, Align research designs, Compare outcomes critically, Export comparison |
| Prerequisites | Phase 8 exit reviewed |
| Dependencies | Two eligible studies and compatibility rules |
| Expected deliverables | Comparison matrix and exported report |
| Required technologies (proposed) | Python analysis service, ReportLab |
| Documentation requirements | Comparison rubric and export layout |
| Testing requirements | Run CMP cases including selection test and artifact inspection |
| Risks | False ranking |
| Completion criteria | Demonstrate comparison matrix and exported report with evidence for all 4 FR-CMP criteria and applicable quality gates |
| Estimated effort | 5 relative units |
| Status | Planned, not started |

## Phase 10 — Research Gap Finder

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the researcher to derive questions worth checking against other studies |
| Scope | Collect limitations, Suggest possible gaps, Plan future study |
| Prerequisites | Phase 9 exit reviewed |
| Dependencies | Limitation records and counterevidence |
| Expected deliverables | Scoped questions with search guidance |
| Required technologies (proposed) | Python, retrieval service |
| Documentation requirements | Suggestion labels and counterexample log |
| Testing requirements | Run GAP cases including annotated review and human assessment |
| Risks | False novelty |
| Completion criteria | Demonstrate scoped questions with search guidance with evidence for all 3 FR-GAP criteria and applicable quality gates |
| Estimated effort | 4 relative units |
| Status | Planned, not started |

## Phase 11 — Literature Review and Citation Generator

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the review author to revise a source-linked synthesis and export references |
| Scope | Draft thematic review, Revise review, Format citations, Export references and review |
| Prerequisites | Phase 10 exit reviewed |
| Dependencies | Reviewed claims, metadata and style fixtures |
| Expected deliverables | Editable review, citations and exports |
| Required technologies (proposed) | Citation.js, python-docx |
| Documentation requirements | Style fixtures and revision rules |
| Testing requirements | Run LIT cases including draft rubric and round-trip inspection |
| Risks | Misattribution |
| Completion criteria | Demonstrate editable review, citations and exports with evidence for all 4 FR-LIT criteria and applicable quality gates |
| Estimated effort | 6 relative units |
| Status | Planned, not started |

## Phase 12 — AI Methodology Visualizer

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the teacher to explain a workflow with a checkable diagram |
| Scope | Plot method workflow, Visualize algorithm and architecture, Export diagram |
| Prerequisites | Phase 11 exit reviewed |
| Dependencies | Method records and graph renderer choice |
| Expected deliverables | Reviewed graphs and diagram export |
| Required technologies (proposed) | TypeScript, diagram renderer to select |
| Documentation requirements | Graph grammar and accessible text guide |
| Testing requirements | Run VIS cases including graph review and file inspection |
| Risks | Invented causal links |
| Completion criteria | Demonstrate reviewed graphs and diagram export with evidence for all 3 FR-VIS criteria and applicable quality gates |
| Estimated effort | 5 relative units |
| Status | Planned, not started |

## Phase 13 — AI Presentation Generator

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the presenter to prepare an editable deck from reviewed material |
| Scope | Plan a deck, Populate evidence slides, Export presentation |
| Prerequisites | Phase 12 exit reviewed |
| Dependencies | Diagram assets and layout fixtures |
| Expected deliverables | Themed presentation and PPTX artifact |
| Required technologies (proposed) | PptxGenJS, chart adapter |
| Documentation requirements | Slide layout and attribution rules |
| Testing requirements | Run PRES cases including outline test and presentation-reader inspection |
| Risks | Clipped text |
| Completion criteria | Demonstrate themed presentation and PPTX artifact with evidence for all 3 FR-PRES criteria and applicable quality gates |
| Estimated effort | 6 relative units |
| Status | Planned, not started |

## Phase 14 — AI Research Video Generator

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Enable the educator to turn a topic or PDF into a verifiable lesson |
| Scope | Choose input and controls, Understand content and extract concepts, Draft educational script, Create storyboard and plan scenes, Generate visual assets, Synthesize narration, Generate subtitles, Compose animation and transitions, Render in background, Preview and download, Revisit video history |
| Prerequisites | Phase 13 exit reviewed |
| Dependencies | Reviewed evidence, narration rights, render host and budget |
| Expected deliverables | Controlled topic/PDF lesson pipeline, preview, download and history |
| Required technologies (proposed) | Remotion, FFmpeg, TTS, visual adapter, Redis, BullMQ |
| Documentation requirements | Storyboard, timing log and render checklist |
| Testing requirements | Run VIDEO cases including form and api boundary test and history scenario test |
| Risks | Cost overrun and narration drift |
| Completion criteria | Demonstrate controlled topic/PDF lesson pipeline, preview, download and history with evidence for all 11 FR-VIDEO criteria and applicable quality gates |
| Estimated effort | 12 relative units |
| Status | Planned, not started |

## Phase 15 — System Integration and Optimization

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Resolve cross-service failure and capacity issues |
| Scope | Full source-to-output paths, resource use and recovery |
| Prerequisites | Core modules available |
| Dependencies | Representative workload and instrumentation |
| Expected deliverables | Integrated release candidate |
| Required technologies (proposed) | Service stack, queue and telemetry tools |
| Documentation requirements | Contract changes, load baseline and recovery procedure |
| Testing requirements | Concurrent reading and rendering, replay, withdrawal and restore |
| Risks | Resource starvation |
| Completion criteria | Integrated journeys repeat with traceable failures and no unresolved isolation issue |
| Estimated effort | 6 relative units |
| Status | Planned, not started |

## Phase 16 — Testing and Evaluation

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Assess correctness and academic quality |
| Scope | Regression, usability, retrieval, citation and video evaluation |
| Prerequisites | Integrated candidate |
| Dependencies | Frozen corpus, permissions and reviewers |
| Expected deliverables | Evidence bundle and defect disposition |
| Required technologies (proposed) | Vitest, Supertest, Pytest, Playwright, Postman |
| Documentation requirements | Case records, evaluation tables and limitations |
| Testing requirements | Run functional, adversarial input, quality and regression suites |
| Risks | Biased sampling |
| Completion criteria | Every requirement has a recorded outcome or explicit unresolved exception and release blockers are resolved |
| Estimated effort | 9 relative units |
| Status | Planned, not started |

## Phase 17 — Deployment

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Prepare a recoverable demonstration environment |
| Scope | Packaging, private networking, monitoring and rollback |
| Prerequisites | Evaluated candidate |
| Dependencies | Approved host, secrets, budget and storage |
| Expected deliverables | Deployed candidate and recovery runbook |
| Required technologies (proposed) | Docker and GitHub Actions candidates |
| Documentation requirements | Deployment record, backup and restore evidence |
| Testing requirements | Smoke, availability, access and rollback drills |
| Risks | Configuration drift |
| Completion criteria | Approved environment passes recorded smoke and recovery checks |
| Estimated effort | 4 relative units |
| Status | Planned, not started |

## Phase 18 — Final Thesis and Viva Preparation

| Planning field | Proposed phase plan |
| --- | --- |
| Objective | Present supported conclusions |
| Scope | Final chapters, references, appendices and demonstration |
| Prerequisites | Evaluation and deployment records |
| Dependencies | Academic rules and submission window |
| Expected deliverables | Formatted thesis, viva notes and demonstration plan |
| Required technologies (proposed) | Approved editor, citation and figure tools |
| Documentation requirements | Reconciled registers, source index and final phase report |
| Testing requirements | Audit citations, figures, page budget and rehearse demonstration |
| Risks | Unsupported claims or late format changes |
| Completion criteria | Thesis matches evidence, unresolved limitations are explicit and submission checklist is reviewed |
| Estimated effort | 7 relative units |
| Status | Planned, not started |
