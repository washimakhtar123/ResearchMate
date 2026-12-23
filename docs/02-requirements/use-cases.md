# Proposed use cases

## UC-01 — Authentication and User Management

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Applicant or account holder |
| Entry condition | Signed out |
| Goal | recover access without exposing another account |
| Normal course | Register, verify the address, sign in, change the profile and sign out |
| Exception | Expired verification link |
| Alternative | A replacement invalidates the prior link |
| Successful exit | The verified account persists and the old session is unusable |
| Related story and family | US-01 / FR-AUTH |

## UC-02 — Research Workspace

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Project owner |
| Entry condition | Signed in |
| Goal | resume reading with notes and sources intact |
| Normal course | Create a project, save a record, annotate it and reopen history |
| Exception | Project was archived |
| Alternative | Offer read-only access or restore |
| Successful exit | The reader can reopen the saved paper, note and history entry |
| Related story and family | US-02 / FR-WORK |

## UC-03 — Research Paper Discovery

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Reader |
| Entry condition | Signed in |
| Goal | screen records before obtaining a PDF |
| Normal course | Search a topic, filter dates, inspect an abstract and save a candidate |
| Exception | Catalogue partially unavailable |
| Alternative | Label partial results and preserve filters |
| Successful exit | The chosen record appears in the intended project |
| Related story and family | US-03 / FR-SEARCH |

## UC-04 — PDF Upload and Document Processing

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Document owner |
| Entry condition | Writable project |
| Goal | check extracted text against original pages |
| Normal course | Submit several files, monitor each and open the first readable page |
| Exception | One file is encrypted |
| Alternative | Reject that item while processing eligible siblings |
| Successful exit | Each receipt has a readable state or a reason for rejection |
| Related story and family | US-04 / FR-PDF |

## UC-05 — AI Research Paper Analyzer

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Student |
| Entry condition | Readable version |
| Goal | understand a study at two levels of detail |
| Normal course | Select a ready study, request a summary and inspect method evidence |
| Exception | Results section unavailable |
| Alternative | Mark the field unavailable |
| Successful exit | The reader can trace a summary to the method page |
| Related story and family | US-05 / FR-ANA |

## UC-06 — RAG-Based Research Chatbot

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Reader |
| Entry condition | Chunk manifest available |
| Goal | ask questions across only my selected papers |
| Normal course | Select indexed versions, ask a question and open the supporting pages |
| Exception | No supporting passage |
| Alternative | Record an abstention and suggest narrowing |
| Successful exit | The saved turn identifies the supporting studies and pages |
| Related story and family | US-06 / FR-RAG |

## UC-07 — Multiple Research Paper Comparison

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Researcher |
| Entry condition | Owned analyses ready |
| Goal | identify meaningful differences between methods |
| Normal course | Choose two studies, align fields, inspect caveats and export |
| Exception | Protocols differ |
| Alternative | Keep cells separate and explain incompatibility |
| Successful exit | The report retains source links and comparison caveats |
| Related story and family | US-07 / FR-CMP |

## UC-08 — Research Gap Finder

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Researcher |
| Entry condition | Selected readable studies |
| Goal | derive questions worth checking against other studies |
| Normal course | Review limitations, inspect evidence and save a possible direction |
| Exception | Another selected study addresses it |
| Alternative | Display counterevidence and narrow the suggestion |
| Successful exit | The saved suggestion includes a wider search plan |
| Related story and family | US-08 / FR-GAP |

## UC-09 — Literature Review and Citation Generator

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Review author |
| Entry condition | Selected supported material |
| Goal | revise a source-linked synthesis and export references |
| Normal course | Select sources, organize themes, edit a claim and export citations |
| Exception | Bibliographic conflict |
| Alternative | Hold the affected reference for review |
| Successful exit | The exported references correspond to the edited review |
| Related story and family | US-09 / FR-LIT |

## UC-10 — AI Methodology Visualizer

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Teacher |
| Entry condition | Reviewed method |
| Goal | explain a workflow with a checkable diagram |
| Normal course | Inspect method steps, select a view, verify edges and export |
| Exception | Sequence is ambiguous |
| Alternative | Mark the edge uncertain for review |
| Successful exit | The exported graph preserves verified method steps |
| Related story and family | US-10 / FR-VIS |

## UC-11 — AI Presentation Generator

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Presenter |
| Entry condition | Reviewed paper |
| Goal | prepare an editable deck from reviewed material |
| Normal course | Choose a study, slide count and theme, check the outline and download |
| Exception | Content exceeds capacity |
| Alternative | Suggest more slides or a shorter scope |
| Successful exit | The presentation opens with the reviewed outline and references |
| Related story and family | US-11 / FR-PRES |

## UC-12 — AI Research Video Generator

| Scenario element | Expected behavior |
| --- | --- |
| Primary actor | Educator |
| Entry condition | Writable project |
| Goal | turn a topic or PDF into a verifiable lesson |
| Normal course | Confirm sources and settings, review a script, submit a render and reopen the preview |
| Exception | Speech generation interrupted |
| Alternative | Resume from checked assets after retry approval |
| Successful exit | The history entry opens an authorized lesson preview |
| Related story and family | US-12 / FR-VIDEO |
