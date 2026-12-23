# User stories by research task

Each proposed story links to the corresponding numbered [use case](use-cases.md). A story covers the entire named requirement family. Detailed checks are in the [acceptance register](acceptance-criteria.md).

## US-01 — Authentication and User Management

As an applicant or account holder, I want to recover access without exposing another account. I need a replacement if my verification link expires.

**Expected handling** — A replacement invalidates the prior link. See UC-01 and FR-AUTH.

## US-02 — Research Workspace

As a project owner, I want to resume reading with notes and sources intact. I may return to an archived project.

**Expected handling** — Offer read-only access or restore. See UC-02 and FR-WORK.

## US-03 — Research Paper Discovery

As a reader, I want to screen records before obtaining a PDF. I need to know if the catalogue returned only part of the result set.

**Expected handling** — Label partial results and preserve filters. See UC-03 and FR-SEARCH.

## US-04 — PDF Upload and Document Processing

As a document owner, I want to check extracted text against original pages. One file in a batch may be unreadable.

**Expected handling** — Reject that item while processing eligible siblings. See UC-04 and FR-PDF.

## US-05 — AI Research Paper Analyzer

As a student, I want to understand a study at two levels of detail. I need to distinguish omitted results from a missing page.

**Expected handling** — Mark the field unavailable. See UC-05 and FR-ANA.

## US-06 — RAG-Based Research Chatbot

As a reader, I want to ask questions across only my selected papers. I need to know when the sources cannot answer my question.

**Expected handling** — Record an abstention and suggest narrowing. See UC-06 and FR-RAG.

## US-07 — Multiple Research Paper Comparison

As a researcher, I want to identify meaningful differences between methods. I need to see why incompatible experiments cannot be ranked.

**Expected handling** — Keep cells separate and explain incompatibility. See UC-07 and FR-CMP.

## US-08 — Research Gap Finder

As a researcher, I want to derive questions worth checking against other studies. I need to see studies that challenge a proposed question.

**Expected handling** — Display counterevidence and narrow the suggestion. See UC-08 and FR-GAP.

## US-09 — Literature Review and Citation Generator

As a review author, I want to revise a source-linked synthesis and export references. I need a warning if two records claim the same DOI.

**Expected handling** — Hold the affected reference for review. See UC-09 and FR-LIT.

## US-10 — AI Methodology Visualizer

As a teacher, I want to explain a workflow with a checkable diagram. I need uncertain steps clearly marked.

**Expected handling** — Mark the edge uncertain for review. See UC-10 and FR-VIS.

## US-11 — AI Presentation Generator

As a presenter, I want to prepare an editable deck from reviewed material. I want to adjust the outline if the content will not fit.

**Expected handling** — Suggest more slides or a shorter scope. See UC-11 and FR-PRES.

## US-12 — AI Research Video Generator

As an educator, I want to turn a topic or PDF into a verifiable lesson. I need to resume after a speech service interruption.

**Expected handling** — Resume from checked assets after retry approval. See UC-12 and FR-VIDEO.
