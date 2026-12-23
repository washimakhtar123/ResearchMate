# Planning decisions and rationale

Accepted entries record instructions governing the project plan. Proposed entries remain subject to feasibility and later validation. No entry represents supervisor approval or implementation evidence.

| ID | State | Decision | Reason and consequence |
| --- | --- | --- | --- |
| D01 | Accepted for planning | Keep Phase 0 documentation-only | Preserve an academic baseline before toolchain choices and code |
| D02 | Accepted for planning | Use the expanded twelve-module brief | Separates workspace, ingestion and visualization for traceability while preserving the synopsis aims |
| D03 | Accepted for planning | Produce educational videos from topics or PDFs | Existing video analysis is excluded. Separate script, image, speech, composition and render responsibilities |
| D04 | Accepted for planning | Treat gap findings as tentative | A selected corpus cannot establish novelty across wider scholarship |
| D05 | Accepted for planning | Use the supplied 200-page distribution | Coordinate development and thesis work while leaving pagination, credentials and approval pending |
| D06 | Proposed | Single application API with private AI and media workers | Centralize authorization while isolating long and resource-intensive operations. Validate operational overhead |
| D07 | Proposed | MongoDB metadata, private binary storage and versioned FAISS partitions | Preserve locators and rebuild indexes separately. Verify deletion and consistency costs |
| D08 | Proposed | Durable job intents with Redis and BullMQ dispatch | Allow retries and reopening without publishing duplicate outputs. Test interruption and recovery |
| D09 | Proposed | Owner-scoped projects and reviewed evidence snapshots | Reduce disclosure and misattribution. Revocation and revalidation add lifecycle work |
| D10 | Proposed | Use replaceable provider adapters and reserve usage | Avoid premature provider commitments. Validate the smallest necessary integration in each phase |

See the [technology comparison](docs/20-architecture-decisions/technology-options.md) and [open decisions](OPEN_QUESTIONS.md). Record later changes with status, evidence, consequences and the decision they supersede.
