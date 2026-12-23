# Functional requirements catalogue

All 12 modules are proposed. Each heading names a required capability. Read the description as an obligation of the system under the stated preconditions. All have Must priority within the requested scope. Verification is planned. Common authorization, cost and deletion rules apply even where a row names a narrower failure. See [business rules](business-rules.md).

## Module 1 — Authentication and User Management

### FR-AUTH-001 — Register account

| Field | Specification |
| --- | --- |
| Description | The system shall create a pending identity without disclosing whether the email is already registered. |
| Actor | Applicant or account holder |
| Preconditions | Signed out |
| Input | Email and password |
| Processing | Normalize address, validate and store a password hash |
| Expected output | Pending identity and neutral acknowledgement |
| Alternative flow | Repeat request gives same public reply |
| Error conditions | Invalid address or weak password |
| Priority | Must |
| Acceptance criteria | AC-AUTH-001 — Two submissions for the same normalized address yield at most one identity |
| Implementation phase | Phase 3 |
| Verification method | TC-AUTH-001 — API and persistence test |

### FR-AUTH-002 — Verify email

| Field | Specification |
| --- | --- |
| Description | The system shall activate an address only after a valid verification link is redeemed. |
| Actor | Applicant or account holder |
| Preconditions | Pending account |
| Input | Single-use email link |
| Processing | Check purpose, lifetime and consumption atomically |
| Expected output | Verified address |
| Alternative flow | Request a replacement link |
| Error conditions | Expired or altered token |
| Priority | Must |
| Acceptance criteria | AC-AUTH-002 — Replaying a used link never reactivates an account |
| Implementation phase | Phase 3 |
| Verification method | TC-AUTH-002 — Token lifecycle test |

### FR-AUTH-003 — Sign in

| Field | Specification |
| --- | --- |
| Description | The system shall grant a new private session only for verified credentials. |
| Actor | Applicant or account holder |
| Preconditions | Verified account |
| Input | Credentials |
| Processing | Check password, throttle failures and rotate session identifier |
| Expected output | Authenticated private session |
| Alternative flow | Offer verification to an eligible user |
| Error conditions | Rejected credentials or throttling |
| Priority | Must |
| Acceptance criteria | AC-AUTH-003 — A valid login opens only that account and invalid input issues no session |
| Implementation phase | Phase 3 |
| Verification method | TC-AUTH-003 — Session integration test |

### FR-AUTH-004 — End and expire sessions

| Field | Specification |
| --- | --- |
| Description | The system shall invalidate access after explicit sign-out or session expiry. |
| Actor | Applicant or account holder |
| Preconditions | Session issued |
| Input | Sign-out action or expiry event |
| Processing | Revoke server session and clear client caches |
| Expected output | Return to sign-in |
| Alternative flow | Repeated logout remains safe |
| Error conditions | Revocation store unavailable |
| Priority | Must |
| Acceptance criteria | AC-AUTH-004 — Both logout and simulated expiry deny the next private read |
| Implementation phase | Phase 3 |
| Verification method | TC-AUTH-004 — Clock-controlled API test |

### FR-AUTH-005 — Recover password

| Field | Specification |
| --- | --- |
| Description | The system shall permit a password change through a time-limited recovery flow. |
| Actor | Applicant or account holder |
| Preconditions | Signed out |
| Input | Address, reset link and new password |
| Processing | Issue neutral reply, validate single-use reset, invalidate existing sessions |
| Expected output | Updated credential |
| Alternative flow | Unknown address gets same acknowledgement |
| Error conditions | Stale reset or invalid password |
| Priority | Must |
| Acceptance criteria | AC-AUTH-005 — After reset the old password and old sessions fail and the new password works |
| Implementation phase | Phase 3 |
| Verification method | TC-AUTH-005 — End-to-end recovery test |

### FR-AUTH-006 — Edit profile

| Field | Specification |
| --- | --- |
| Description | The system shall allow account holders to amend their own display preferences. |
| Actor | Applicant or account holder |
| Preconditions | Active account |
| Input | Display name and preferences |
| Processing | Allow only editable fields for the active identity |
| Expected output | Persisted profile |
| Alternative flow | Cancel leaves prior values |
| Error conditions | Invalid length or protected field |
| Priority | Must |
| Acceptance criteria | AC-AUTH-006 — Reload shows accepted name and owner changes are refused |
| Implementation phase | Phase 3 |
| Verification method | TC-AUTH-006 — Form and API test |

### FR-AUTH-007 — Isolate accounts

| Field | Specification |
| --- | --- |
| Description | The system shall confine all reads and changes to resources owned by the signed-in account. |
| Actor | Applicant or account holder |
| Preconditions | Two accounts with private records |
| Input | Object, job or download identifier |
| Processing | Derive owner from session and constrain every lookup and mutation |
| Expected output | Only owned resources |
| Alternative flow | Missing and foreign objects share response |
| Error conditions | Invalid session or stale grant |
| Priority | Must |
| Acceptance criteria | AC-AUTH-007 — A second account cannot list, read, edit, export or delete the first account’s objects |
| Implementation phase | Phase 3 |
| Verification method | TC-AUTH-007 — Two-account authorization suite |

## Module 2 — Research Workspace

### FR-WORK-001 — Manage projects

| Field | Specification |
| --- | --- |
| Description | The system shall let an owner organize projects and control their lifecycle. |
| Actor | Project owner |
| Preconditions | Signed in |
| Input | Title, description and action |
| Processing | Create, rename, archive, restore or confirm deletion within owner scope |
| Expected output | Updated project list |
| Alternative flow | Cancel destructive action |
| Error conditions | Blank title or stale revision |
| Priority | Must |
| Acceptance criteria | AC-WORK-001 — Rename survives refresh, archive is reversible and deletion blocks reads |
| Implementation phase | Phase 4 |
| Verification method | TC-WORK-001 — Lifecycle test |

### FR-WORK-002 — Save papers and bookmarks

| Field | Specification |
| --- | --- |
| Description | The system shall distinguish a saved paper from a shortcut to a specific reading position. |
| Actor | Project owner |
| Preconditions | Writable project |
| Input | Paper record or existing item and locator |
| Processing | Link by stable identity and upsert bookmark independently |
| Expected output | Saved reading list with positions |
| Alternative flow | Remove bookmark while keeping paper |
| Error conditions | Invalid target or page |
| Priority | Must |
| Acceptance criteria | AC-WORK-002 — Repeated save creates one link and reopening a bookmark restores position |
| Implementation phase | Phase 4 |
| Verification method | TC-WORK-002 — Workspace integration test |

### FR-WORK-003 — Reopen research history

| Field | Specification |
| --- | --- |
| Description | The system shall let readers resume previous activity in chronological context. |
| Actor | Project owner |
| Preconditions | Owned project |
| Input | Activity type and cursor |
| Processing | Order permitted search, reading and generation events by time and ID |
| Expected output | Paged activity list |
| Alternative flow | Empty history prompts a first task |
| Error conditions | Stale cursor |
| Priority | Must |
| Acceptance criteria | AC-WORK-003 — Paging a fixed history never repeats entries or opens deleted content |
| Implementation phase | Phase 4 |
| Verification method | TC-WORK-003 — Pagination test |

### FR-WORK-004 — Manage personal notes

| Field | Specification |
| --- | --- |
| Description | The system shall support private annotations that can refer to individual paper pages. |
| Actor | Project owner |
| Preconditions | Owned paper or project |
| Input | Note text, optional page and revision |
| Processing | Validate, store changes and check revision on edit or deletion |
| Expected output | Private versioned note |
| Alternative flow | Discard local draft |
| Error conditions | Concurrent edit |
| Priority | Must |
| Acceptance criteria | AC-WORK-004 — Stale edits preserve the newer note and deletion removes it from the list |
| Implementation phase | Phase 4 |
| Verification method | TC-WORK-004 — Concurrency test |

### FR-WORK-005 — Retain generated outputs

| Field | Specification |
| --- | --- |
| Description | The system shall let owners reopen a particular generated revision through their workspace. |
| Actor | Project owner |
| Preconditions | Completed owned output |
| Input | Output ID and label |
| Processing | Save reference to version and sources, check availability on reopen |
| Expected output | Reusable output entry |
| Alternative flow | Rename saved entry |
| Error conditions | Deleted source or failed job |
| Priority | Must |
| Acceptance criteria | AC-WORK-005 — A saved draft opens the same revision and a withdrawn result cannot be fetched |
| Implementation phase | Phase 4 |
| Verification method | TC-WORK-005 — Integration test |

## Module 3 — Research Paper Discovery

### FR-SEARCH-001 — Search by topic or keywords

| Field | Specification |
| --- | --- |
| Description | The system shall support exploratory topic searches and precise keyword queries. |
| Actor | Reader |
| Preconditions | Signed in |
| Input | Topic phrase or keyword list |
| Processing | Normalize query, route to enabled catalogue and deduplicate candidates |
| Expected output | Paged academic results with provider labels |
| Alternative flow | No matches invites refinement |
| Error conditions | Empty query or provider timeout |
| Priority | Must |
| Acceptance criteria | AC-SEARCH-001 — Both modes preserve query and return matching fixture IDs without duplicate DOIs |
| Implementation phase | Phase 5 |
| Verification method | TC-SEARCH-001 — Adapter fixture test |

### FR-SEARCH-002 — Inspect bibliographic metadata

| Field | Specification |
| --- | --- |
| Description | The system shall show which bibliographic details came from the catalogue and which remain unknown. |
| Actor | Reader |
| Preconditions | Selected result |
| Input | Record ID |
| Processing | Map title, ordered authors, year, abstract and DOI with provenance |
| Expected output | Paper detail view |
| Alternative flow | Show unavailable for absent fields |
| Error conditions | Malformed provider data |
| Priority | Must |
| Acceptance criteria | AC-SEARCH-002 — A record without DOI retains author order and never gains a synthetic DOI |
| Implementation phase | Phase 5 |
| Verification method | TC-SEARCH-002 — Mapping test |

### FR-SEARCH-003 — Filter results

| Field | Specification |
| --- | --- |
| Description | The system shall narrow the candidate list using stated author and publication criteria. |
| Actor | Reader |
| Preconditions | Active query |
| Input | Year interval and author |
| Processing | Validate bounds and apply supported predicates before paging |
| Expected output | Filtered set with visible criteria |
| Alternative flow | Clear filters restores search |
| Error conditions | Reversed interval or unsupported filter |
| Priority | Must |
| Acceptance criteria | AC-SEARCH-003 — Boundary years are included and excluded authors stay absent |
| Implementation phase | Phase 5 |
| Verification method | TC-SEARCH-003 — Search scenario test |

### FR-SEARCH-004 — Discover related studies

| Field | Specification |
| --- | --- |
| Description | The system shall help readers follow a seed paper to candidate studies with an explained connection. |
| Actor | Reader |
| Preconditions | Seed paper |
| Input | Seed ID and related action |
| Processing | Retrieve candidates using supported links or labelled topic overlap and exclude seed |
| Expected output | Related list with rationale |
| Alternative flow | No related record available |
| Error conditions | Stale seed |
| Priority | Must |
| Acceptance criteria | AC-SEARCH-004 — Seed never appears as a related result and the basis is visible |
| Implementation phase | Phase 5 |
| Verification method | TC-SEARCH-004 — Fixture comparison |

### FR-SEARCH-005 — Save discovery result

| Field | Specification |
| --- | --- |
| Description | The system shall preserve a chosen discovery record in the selected project. |
| Actor | Reader |
| Preconditions | Writable project and selected record |
| Input | Project and result IDs |
| Processing | Check ownership and copy permitted metadata with source identity |
| Expected output | Workspace entry |
| Alternative flow | Already saved opens prior entry |
| Error conditions | Expired record or inaccessible project |
| Priority | Must |
| Acceptance criteria | AC-SEARCH-005 — Saved metadata can be reopened without implying full-text access |
| Implementation phase | Phase 5 |
| Verification method | TC-SEARCH-005 — Cross-module test |

## Module 4 — PDF Upload and Document Processing

### FR-PDF-001 — Accept single and batch uploads

| Field | Specification |
| --- | --- |
| Description | The system shall accept each eligible PDF independently of the other files in a submission. |
| Actor | Document owner |
| Preconditions | Writable project |
| Input | One or more PDF files |
| Processing | Stage privately, check size, signature, parser eligibility and limits per file |
| Expected output | Itemized receipts or rejections |
| Alternative flow | Reuse identical accepted version after confirmation |
| Error conditions | Non-PDF, corrupt or protected file |
| Priority | Must |
| Acceptance criteria | AC-PDF-001 — A valid single file queues once and a mixed batch reports each failure separately |
| Implementation phase | Phase 6 |
| Verification method | TC-PDF-001 — Upload boundary tests |

### FR-PDF-002 — Extract page text

| Field | Specification |
| --- | --- |
| Description | The system shall recover readable text without losing the original pagination. |
| Actor | Document owner |
| Preconditions | Validated file |
| Input | Immutable document version |
| Processing | Read pages in order, retain physical number, page label and extraction warnings |
| Expected output | Page text and status per page |
| Alternative flow | Flag scans for review |
| Error conditions | Parser timeout or no usable text |
| Priority | Must |
| Acceptance criteria | AC-PDF-002 — Blank pages preserve numbering and a wholly unreadable file never becomes ready |
| Implementation phase | Phase 6 |
| Verification method | TC-PDF-002 — Golden PDF test |

### FR-PDF-003 — Identify metadata and sections

| Field | Specification |
| --- | --- |
| Description | The system shall associate bibliographic clues and section headings with the pages they describe. |
| Actor | Document owner |
| Preconditions | Extracted pages |
| Input | Metadata tags, headings and layout |
| Processing | Compare header and embedded fields and mark section ranges with confidence |
| Expected output | Title, authors and section map |
| Alternative flow | Use page-only locators for uncertain headings |
| Error conditions | Conflicting metadata |
| Priority | Must |
| Acceptance criteria | AC-PDF-003 — A known heading links to its first page and a conflict stays flagged |
| Implementation phase | Phase 6 |
| Verification method | TC-PDF-003 — Annotated document review |

### FR-PDF-004 — Chunk documents

| Field | Specification |
| --- | --- |
| Description | The system shall create addressable evidence passages suitable for retrieval. |
| Actor | Document owner |
| Preconditions | Readable page ranges |
| Input | Text spans and chunk policy |
| Processing | Split at boundaries with bounded overlap and record offsets |
| Expected output | Stable chunk manifest |
| Alternative flow | Split an oversized paragraph into overlapping spans |
| Error conditions | Missing page anchors |
| Priority | Must |
| Acceptance criteria | AC-PDF-004 — Every retained span resolves to the correct version and original page range |
| Implementation phase | Phase 6 |
| Verification method | TC-PDF-004 — Span reconstruction test |

### FR-PDF-005 — View original PDF

| Field | Specification |
| --- | --- |
| Description | The system shall let the owner inspect the exact page behind a document reference. |
| Actor | Document owner |
| Preconditions | Authorized document |
| Input | Version and optional page |
| Processing | Check active access, stream private content and navigate |
| Expected output | Viewer at requested page |
| Alternative flow | Open first page by default |
| Error conditions | Missing version or invalid page |
| Priority | Must |
| Acceptance criteria | AC-PDF-005 — A locator opens the matching physical page and invalid pages show a recoverable error |
| Implementation phase | Phase 6 |
| Verification method | TC-PDF-005 — Browser navigation test |

## Module 5 — AI Research Paper Analyzer

### FR-ANA-001 — Summarize at two depths

| Field | Specification |
| --- | --- |
| Description | The system shall offer concise and section-level accounts grounded in the same study. |
| Actor | Student |
| Preconditions | Readable version |
| Input | Short or detailed mode |
| Processing | Condense selected sections and attach locators to factual claims |
| Expected output | Overview or sectioned summary |
| Alternative flow | Return partial coverage with warning |
| Error conditions | Insufficient readable evidence |
| Priority | Must |
| Acceptance criteria | AC-ANA-001 — Short mode presents a synopsis and detailed mode separates methods and findings with evidence |
| Implementation phase | Phase 7 |
| Verification method | TC-ANA-001 — Rubric review |

### FR-ANA-002 — Extract purpose

| Field | Specification |
| --- | --- |
| Description | The system shall separate the research problem from the objectives proposed to address it. |
| Actor | Student |
| Preconditions | Readable study |
| Input | Introduction and abstract spans |
| Processing | Distinguish the stated problem from intended objectives |
| Expected output | Problem statement and objectives |
| Alternative flow | Show multiple stated objectives |
| Error conditions | Unclear aim |
| Priority | Must |
| Acceptance criteria | AC-ANA-002 — A study that gives an aim without a problem leaves the latter unreported |
| Implementation phase | Phase 7 |
| Verification method | TC-ANA-002 — Annotated field test |

### FR-ANA-003 — Explain study design

| Field | Specification |
| --- | --- |
| Description | The system shall explain how the study was conducted using only its reported design details. |
| Actor | Student |
| Preconditions | Methods evidence available |
| Input | Methods and dataset passages |
| Processing | Separate methodology, algorithms, datasets and experimental setup |
| Expected output | Linked design fields |
| Alternative flow | Mark non-algorithmic study as inapplicable |
| Error conditions | Unreadable table |
| Priority | Must |
| Acceptance criteria | AC-ANA-003 — A named dataset and algorithm map to distinct supporting spans without assuming a split |
| Implementation phase | Phase 7 |
| Verification method | TC-ANA-003 — Expert field review |

### FR-ANA-004 — Report findings and boundaries

| Field | Specification |
| --- | --- |
| Description | The system shall preserve reported findings, author interpretations and stated limitations as distinct fields. |
| Actor | Student |
| Preconditions | Readable study |
| Input | Results and discussion |
| Processing | Bind values to units and conditions, distinguish findings, limitations and conclusions |
| Expected output | Evidence-linked outcome record |
| Alternative flow | Flag contradictory statements |
| Error conditions | Missing supporting passage |
| Priority | Must |
| Acceptance criteria | AC-ANA-004 — An author conclusion stays separate from measured results and missing limitations remain unknown |
| Implementation phase | Phase 7 |
| Verification method | TC-ANA-004 — Claim audit |

### FR-ANA-005 — Explain key terms

| Field | Specification |
| --- | --- |
| Description | The system shall help a reader interpret unfamiliar terminology in its local context. |
| Actor | Student |
| Preconditions | Ready analysis |
| Input | Keyword list or selected phrase |
| Processing | Separate author keywords from extracted terms and simplify with context |
| Expected output | Keywords and plain explanation |
| Alternative flow | Retain original specialist wording alongside paraphrase |
| Error conditions | Ambiguous acronym |
| Priority | Must |
| Acceptance criteria | AC-ANA-005 — A defined term links to its occurrence and an undefined abbreviation stays uncertain |
| Implementation phase | Phase 7 |
| Verification method | TC-ANA-005 — Human comprehension rubric |

## Module 6 — RAG-Based Research Chatbot

### FR-RAG-001 — Index evidence

| Field | Specification |
| --- | --- |
| Description | The system shall make eligible passages searchable under a compatible embedding revision. |
| Actor | Reader |
| Preconditions | Chunk manifest available |
| Input | Chunk IDs and model revision |
| Processing | Embed spans and publish a complete versioned vector index in private scope |
| Expected output | Queryable index revision |
| Alternative flow | Reuse matching completed revision |
| Error conditions | Dimension mismatch or interrupted write |
| Priority | Must |
| Acceptance criteria | AC-RAG-001 — Partial or mismatched indexes are never selected for retrieval |
| Implementation phase | Phase 8 |
| Verification method | TC-RAG-001 — Index consistency test |

### FR-RAG-002 — Retrieve relevant context

| Field | Specification |
| --- | --- |
| Description | The system shall select relevant passages only from the current permitted study set. |
| Actor | Reader |
| Preconditions | Selected indexed papers |
| Input | Question and source set |
| Processing | Encode query, search authorized partitions and rerank distinct supporting passages |
| Expected output | Bounded context with page and section metadata |
| Alternative flow | Ask to refine broad query |
| Error conditions | Empty query or stale index |
| Priority | Must |
| Acceptance criteria | AC-RAG-002 — Excluded documents never appear even when their semantic score is higher |
| Implementation phase | Phase 8 |
| Verification method | TC-RAG-002 — Retrieval fixture test |

### FR-RAG-003 — Answer with citations

| Field | Specification |
| --- | --- |
| Description | The system shall answer questions using verifiable references to the original passages. |
| Actor | Reader |
| Preconditions | Authorized retrieved context |
| Input | Question and evidence bundle |
| Processing | Generate a constrained draft and verify cited handles and claim support |
| Expected output | Answer with page links and available section names |
| Alternative flow | Separate conflicting accounts by paper |
| Error conditions | Invented locator or provider failure |
| Priority | Must |
| Acceptance criteria | AC-RAG-003 — Each factual sentence resolves to a selected passage and invented handles are suppressed |
| Implementation phase | Phase 8 |
| Verification method | TC-RAG-003 — Claim-by-claim review |

### FR-RAG-004 — Abstain on weak evidence

| Field | Specification |
| --- | --- |
| Description | The system shall identify the part of a question that cannot be answered from available material. |
| Actor | Reader |
| Preconditions | Question within an active session |
| Input | Retrieved set and coverage checks |
| Processing | Detect missing or inadequate support and withhold unsupported claims |
| Expected output | Explicit insufficiency notice and next step |
| Alternative flow | Answer supported subquestions separately |
| Error conditions | Retrieval unavailable |
| Priority | Must |
| Acceptance criteria | AC-RAG-004 — An unanswerable fixture gets no invented result and an outage has a distinct error |
| Implementation phase | Phase 8 |
| Verification method | TC-RAG-004 — Negative question suite |

### FR-RAG-005 — Persist multi-document chat

| Field | Specification |
| --- | --- |
| Description | The system shall preserve the context and attribution of each turn across visits. |
| Actor | Reader |
| Preconditions | Owned project with indexed documents |
| Input | Document selection, thread and follow-up |
| Processing | Store ordered turns with source snapshots and recheck access on resume |
| Expected output | History with per-turn evidence |
| Alternative flow | Changing selection starts a new context |
| Error conditions | Revoked source |
| Priority | Must |
| Acceptance criteria | AC-RAG-005 — A resumed two-paper thread preserves attribution and removed sources cannot enter later prompts |
| Implementation phase | Phase 8 |
| Verification method | TC-RAG-005 — Conversation replay test |

## Module 7 — Multiple Research Paper Comparison

### FR-CMP-001 — Select studies

| Field | Specification |
| --- | --- |
| Description | The system shall establish an explicit comparison set of distinct research studies. |
| Actor | Researcher |
| Preconditions | Owned analyses ready |
| Input | Two or more version IDs |
| Processing | Reject duplicates and freeze a comparison set |
| Expected output | Identifiable study columns |
| Alternative flow | Replace a selected study |
| Error conditions | Fewer than two distinct studies |
| Priority | Must |
| Acceptance criteria | AC-CMP-001 — Two versions of one study alone cannot satisfy the distinct-study rule |
| Implementation phase | Phase 9 |
| Verification method | TC-CMP-001 — Selection test |

### FR-CMP-002 — Align research designs

| Field | Specification |
| --- | --- |
| Description | The system shall place corresponding design details side by side with source attribution. |
| Actor | Researcher |
| Preconditions | Valid selection |
| Input | Objectives, algorithms, datasets and methodology fields |
| Processing | Normalize labels while retaining original terms and source links |
| Expected output | Study-by-field matrix |
| Alternative flow | Show unreported fields |
| Error conditions | Incompatible schema |
| Priority | Must |
| Acceptance criteria | AC-CMP-002 — Each populated design cell links to its own study and absent values stay blank with a reason |
| Implementation phase | Phase 9 |
| Verification method | TC-CMP-002 — Matrix audit |

### FR-CMP-003 — Compare outcomes critically

| Field | Specification |
| --- | --- |
| Description | The system shall qualify agreements and differences by the conditions of the studies. |
| Actor | Researcher |
| Preconditions | Aligned studies |
| Input | Results, units, protocols and limitations |
| Processing | Check compatibility and separate common findings from inferred strengths and weaknesses |
| Expected output | Qualified synthesis and caveats |
| Alternative flow | Show values side by side without ranking |
| Error conditions | Missing units or mixed benchmarks |
| Priority | Must |
| Acceptance criteria | AC-CMP-003 — A mismatched evaluation split prevents a winner claim and retains both limitations |
| Implementation phase | Phase 9 |
| Verification method | TC-CMP-003 — Reviewer challenge set |

### FR-CMP-004 — Export comparison

| Field | Specification |
| --- | --- |
| Description | The system shall preserve caveats and evidence when a comparison leaves the workspace. |
| Actor | Researcher |
| Preconditions | Saved matrix |
| Input | Revision and export action |
| Processing | Lay out report with legends, source list and caveats |
| Expected output | Downloadable comparison report |
| Alternative flow | Reuse current export |
| Error conditions | Export failure or stale revision |
| Priority | Must |
| Acceptance criteria | AC-CMP-004 — Opening the report reproduces the selected studies, caveats and citations |
| Implementation phase | Phase 9 |
| Verification method | TC-CMP-004 — Artifact inspection |

## Module 8 — Research Gap Finder

### FR-GAP-001 — Collect limitations

| Field | Specification |
| --- | --- |
| Description | The system shall distinguish limitations stated by the authors from omissions noticed by a reader. |
| Actor | Researcher |
| Preconditions | Selected readable studies |
| Input | Discussion, omissions and future work |
| Processing | Separate explicit limitations from reviewer observations and tag evidence |
| Expected output | Limitation register |
| Alternative flow | Record unresolved coverage |
| Error conditions | No readable evidence |
| Priority | Must |
| Acceptance criteria | AC-GAP-001 — An inferred omission is never attributed to an author |
| Implementation phase | Phase 10 |
| Verification method | TC-GAP-001 — Annotated review |

### FR-GAP-002 — Suggest possible gaps

| Field | Specification |
| --- | --- |
| Description | The system shall propose bounded research questions subject to verification against wider literature. |
| Actor | Researcher |
| Preconditions | Limitation register available |
| Input | Scoped limitations and contrasting findings |
| Processing | Group repeated constraints and check for counterevidence in selected sources |
| Expected output | Tentative missing areas with source links and scope |
| Alternative flow | Discard contradicted suggestion |
| Error conditions | Unsupported generalization |
| Priority | Must |
| Acceptance criteria | AC-GAP-002 — Each suggestion identifies its source set and requires wider literature verification |
| Implementation phase | Phase 10 |
| Verification method | TC-GAP-002 — Counterexample audit |

### FR-GAP-003 — Plan future study

| Field | Specification |
| --- | --- |
| Description | The system shall turn a supported limitation into a possible study direction and search plan. |
| Actor | Researcher |
| Preconditions | Supported suggestion |
| Input | Candidate question and constraints |
| Processing | Form research topics, possible directions and search terms for verification |
| Expected output | Editable investigation plan |
| Alternative flow | Mark already addressed after further reading |
| Error conditions | No supporting limitation |
| Priority | Must |
| Acceptance criteria | AC-GAP-003 — A proposed topic links to a limitation and includes a wider search step without asserting novelty |
| Implementation phase | Phase 10 |
| Verification method | TC-GAP-003 — Human assessment |

## Module 9 — Literature Review and Citation Generator

### FR-LIT-001 — Draft thematic review

| Field | Specification |
| --- | --- |
| Description | The system shall organize findings around shared themes while retaining conflicting observations. |
| Actor | Review author |
| Preconditions | Selected supported material |
| Input | Sources and focus |
| Processing | Group claims by theme and arrange dated evidence within each theme |
| Expected output | Source-linked draft with qualified trends |
| Alternative flow | Show mixed findings and undated items separately |
| Error conditions | Insufficient comparable observations |
| Priority | Must |
| Acceptance criteria | AC-LIT-001 — An isolated study cannot produce a temporal trend and each synthesis has sources |
| Implementation phase | Phase 11 |
| Verification method | TC-LIT-001 — Draft rubric |

### FR-LIT-002 — Revise review

| Field | Specification |
| --- | --- |
| Description | The system shall allow review authors to refine drafts without losing earlier revisions. |
| Actor | Review author |
| Preconditions | Saved draft |
| Input | Edited text and revision |
| Processing | Preserve prior version and flag changed claims for renewed evidence checks |
| Expected output | Editable revision with review state |
| Alternative flow | Restore previous text as new revision |
| Error conditions | Edit conflict |
| Priority | Must |
| Acceptance criteria | AC-LIT-002 — Changing a numerical claim invalidates its previous verification state |
| Implementation phase | Phase 11 |
| Verification method | TC-LIT-002 — Revision test |

### FR-LIT-003 — Format citations

| Field | Specification |
| --- | --- |
| Description | The system shall render checked references in the selected academic style. |
| Actor | Review author |
| Preconditions | Selected records |
| Input | Metadata and APA or IEEE choice |
| Processing | Resolve conflicts, preserve author order and format from checked fields |
| Expected output | Styled citations and bibliography |
| Alternative flow | Mark incomplete metadata |
| Error conditions | Conflicting DOI or missing required fields |
| Priority | Must |
| Acceptance criteria | AC-LIT-003 — Approved reference fixtures match both selected styles and duplicates resolve consistently |
| Implementation phase | Phase 11 |
| Verification method | TC-LIT-003 — Style fixture comparison |

### FR-LIT-004 — Export references and review

| Field | Specification |
| --- | --- |
| Description | The system shall allow reuse of reviewed references and prose in external academic documents. |
| Actor | Review author |
| Preconditions | Reviewed revision |
| Input | BibTeX or document request |
| Processing | Generate unique citation keys or a document with linked bibliography |
| Expected output | BibTeX file or editable review document |
| Alternative flow | Export eligible subset with explicit selection |
| Error conditions | Unresolved citation in selected set |
| Priority | Must |
| Acceptance criteria | AC-LIT-004 — BibTeX entries parse with unique keys and document citations resolve to bibliography entries |
| Implementation phase | Phase 11 |
| Verification method | TC-LIT-004 — Round-trip inspection |

## Module 10 — AI Methodology Visualizer

### FR-VIS-001 — Plot method workflow

| Field | Specification |
| --- | --- |
| Description | The system shall show the sequence and dependencies of the reported research procedure. |
| Actor | Teacher |
| Preconditions | Reviewed method |
| Input | Ordered steps, dependencies and evidence |
| Processing | Build a directed flowchart with branch conditions and source handles |
| Expected output | Methodology or research workflow view |
| Alternative flow | Show unordered groups when sequence unknown |
| Error conditions | Disconnected required step |
| Priority | Must |
| Acceptance criteria | AC-VIS-001 — An annotated workflow preserves ordering and explicitly flags uncertain edges |
| Implementation phase | Phase 12 |
| Verification method | TC-VIS-001 — Graph review |

### FR-VIS-002 — Visualize algorithm and architecture

| Field | Specification |
| --- | --- |
| Description | The system shall represent both procedural decisions and structural relationships in their appropriate views. |
| Actor | Teacher |
| Preconditions | Relevant procedure or system description |
| Input | View type and evidence |
| Processing | Map algorithm decisions or system components and their exchanges to labelled nodes |
| Expected output | Algorithm view or system architecture diagram |
| Alternative flow | Offer a partial diagram |
| Error conditions | Unsupported inferred dependency |
| Priority | Must |
| Acceptance criteria | AC-VIS-002 — Each view distinguishes decisions from data movement and omits fabricated links |
| Implementation phase | Phase 12 |
| Verification method | TC-VIS-002 — Diagram audit |

### FR-VIS-003 — Export diagram

| Field | Specification |
| --- | --- |
| Description | The system shall retain method labels, edge directions and source information in the exported visual. |
| Actor | Teacher |
| Preconditions | Reviewed graph |
| Input | Graph revision and format |
| Processing | Render sanitized diagram with text description and source legend |
| Expected output | Downloadable diagram |
| Alternative flow | Provide text description if layout fails |
| Error conditions | Unsafe label or rendering error |
| Priority | Must |
| Acceptance criteria | AC-VIS-003 — Export preserves labels, directions and attribution without executable content |
| Implementation phase | Phase 12 |
| Verification method | TC-VIS-003 — File inspection |

## Module 11 — AI Presentation Generator

### FR-PRES-001 — Plan a deck

| Field | Specification |
| --- | --- |
| Description | The system shall adapt a research explanation to a chosen theme and feasible slide count. |
| Actor | Presenter |
| Preconditions | Reviewed paper |
| Input | Slide count, theme and audience |
| Processing | Allocate title, method, findings and references within requested count |
| Expected output | Editable outline and theme preview |
| Alternative flow | Propose a feasible count |
| Error conditions | Insufficient room for required content |
| Priority | Must |
| Acceptance criteria | AC-PRES-001 — An accepted count includes references and changing theme preserves ordering |
| Implementation phase | Phase 13 |
| Verification method | TC-PRES-001 — Outline test |

### FR-PRES-002 — Populate evidence slides

| Field | Specification |
| --- | --- |
| Description | The system shall convert supported methods and findings into readable visual material. |
| Actor | Presenter |
| Preconditions | Accepted outline |
| Input | Analysis, diagrams and verified data |
| Processing | Summarize methodology and findings, plot supported quantities and annotate sources |
| Expected output | Slide previews with captions |
| Alternative flow | Use qualitative diagram where data lack units |
| Error conditions | Missing attribution |
| Priority | Must |
| Acceptance criteria | AC-PRES-002 — A qualitative paper gains no invented numeric chart and a quantitative axis retains units |
| Implementation phase | Phase 13 |
| Verification method | TC-PRES-002 — Visual review |

### FR-PRES-003 — Export presentation

| Field | Specification |
| --- | --- |
| Description | The system shall deliver a presentation that can be opened and edited independently. |
| Actor | Presenter |
| Preconditions | Reviewed slides |
| Input | Presentation revision |
| Processing | Build PPTX with theme, diagram assets and reference slide |
| Expected output | Private PPTX download |
| Alternative flow | Regenerate after layout correction |
| Error conditions | Overflow or missing asset |
| Priority | Must |
| Acceptance criteria | AC-PRES-003 — Reopened deck has requested count, readable content and matching references |
| Implementation phase | Phase 13 |
| Verification method | TC-PRES-003 — Presentation-reader inspection |

## Module 12 — AI Research Video Generator

### FR-VIDEO-001 — Choose input and controls

| Field | Specification |
| --- | --- |
| Description | The system shall capture a topic or PDF and validate the requested production settings. |
| Actor | Educator |
| Preconditions | Writable project |
| Input | Topic or PDF, language, duration, presentation style and narration settings |
| Processing | Validate one input path, rights, supported combinations and budget |
| Expected output | Saved production brief |
| Alternative flow | Route a new PDF through ingestion |
| Error conditions | Existing video, invalid duration or unavailable voice |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-001 — Both input paths retain selected controls and a video upload is refused before processing |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-001 — Form and API boundary test |

### FR-VIDEO-002 — Understand content and extract concepts

| Field | Specification |
| --- | --- |
| Description | The system shall derive an evidence-backed teaching outline from the selected source material. |
| Actor | Educator |
| Preconditions | Accepted brief |
| Input | Permitted topic records or readable PDF spans |
| Processing | Identify objectives, concepts, prerequisites and limitations with provenance |
| Expected output | Reviewable concept list |
| Alternative flow | Ask reader to narrow topic or supply material |
| Error conditions | No credible supporting text |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-002 — An unsupported topic pauses before scripting and each retained concept has evidence |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-002 — Evidence review |

### FR-VIDEO-003 — Draft educational script

| Field | Specification |
| --- | --- |
| Description | The system shall let the educator review the exact words intended for narration. |
| Actor | Educator |
| Preconditions | Confirmed concepts |
| Input | Evidence, audience, language and duration |
| Processing | Plan an introduction, explanation and recap with claim references and speech budget |
| Expected output | Editable script with citations |
| Alternative flow | Shorten after reader review |
| Error conditions | Unsupported factual line |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-003 — A reviewer can inspect the passage behind each claim and block an inaccurate draft |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-003 — Script rubric |

### FR-VIDEO-004 — Create storyboard and plan scenes

| Field | Specification |
| --- | --- |
| Description | The system shall divide the lesson into ordered scenes with a clear visual and timing plan. |
| Actor | Educator |
| Preconditions | Reviewed script |
| Input | Narration segments and style |
| Processing | Assign ordered scene IDs, duration estimates, visual intent and transitions |
| Expected output | Timed storyboard |
| Alternative flow | Split a dense scene |
| Error conditions | Unassigned segment or impossible duration |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-004 — Every narration segment maps to a scene and planned intervals fit the selected budget |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-004 — Timeline test |

### FR-VIDEO-005 — Generate visual assets

| Field | Specification |
| --- | --- |
| Description | The system shall supply each scene with a relevant and permitted illustration or diagram. |
| Actor | Educator |
| Preconditions | Reviewed scene plan |
| Input | Visual briefs and diagram specifications |
| Processing | Produce relevant illustrations or diagrams, record provenance and check labels |
| Expected output | Approved scene assets |
| Alternative flow | Use a labelled schematic instead |
| Error conditions | Unsafe, unlicensed or misleading image |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-005 — Unapproved assets cannot enter composition and schematic labels match reviewed concepts |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-005 — Asset checklist |

### FR-VIDEO-006 — Synthesize narration

| Field | Specification |
| --- | --- |
| Description | The system shall produce intelligible speech from the approved text and voice settings. |
| Actor | Educator |
| Preconditions | Approved script |
| Input | Voice, pace, pronunciation hints and scene text |
| Processing | Request speech per scene and measure returned durations |
| Expected output | Narration clips and timing map |
| Alternative flow | Revise pace or shorten script with review |
| Error conditions | Timeout or missing clip |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-006 — A changed line invalidates its old audio and a missing clip blocks render |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-006 — Audio manifest test |

### FR-VIDEO-007 — Generate subtitles

| Field | Specification |
| --- | --- |
| Description | The system shall align readable subtitles to the actual spoken material. |
| Actor | Educator |
| Preconditions | Measured narration |
| Input | Final spoken text and timing map |
| Processing | Segment captions and align cues with speech |
| Expected output | Timed subtitle track and transcript |
| Alternative flow | Correct terminology manually |
| Error conditions | Overlapping cues or missing segment |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-007 — Cues cover all spoken segments in order and end within the audio timeline |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-007 — Timing and listening review |

### FR-VIDEO-008 — Compose animation and transitions

| Field | Specification |
| --- | --- |
| Description | The system shall coordinate movement, transitions and captions on a consistent timeline. |
| Actor | Educator |
| Preconditions | Approved scene assets |
| Input | Storyboard, narration and captions |
| Processing | Schedule layers, motion and transitions on one time base |
| Expected output | Versioned composition manifest |
| Alternative flow | Select reduced motion |
| Error conditions | Timing drift or missing layer |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-008 — Transitions preserve readable captions and no required scene disappears |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-008 — Frame sampling |

### FR-VIDEO-009 — Render in background

| Field | Specification |
| --- | --- |
| Description | The system shall allow a lesson to finish rendering after the user leaves the page. |
| Actor | Educator |
| Preconditions | Valid composition |
| Input | Manifest revision and request key |
| Processing | Enqueue, checkpoint, compose frames, encode and inspect media |
| Expected output | Job status and private finished video |
| Alternative flow | Resume a recoverable attempt |
| Error conditions | Worker loss or encoding error |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-009 — Duplicate submission produces one published result and broken media stays hidden |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-009 — Worker failure simulation |

### FR-VIDEO-010 — Preview and download

| Field | Specification |
| --- | --- |
| Description | The system shall offer playback and retrieval of the same inspected media revision. |
| Actor | Educator |
| Preconditions | Ready owned video |
| Input | Video ID and requested action |
| Processing | Recheck ownership and stream preview or authorize file retrieval |
| Expected output | Playable preview and downloadable artifact |
| Alternative flow | Retry interrupted access |
| Error conditions | Expired grant or revoked source |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-010 — Preview and download resolve to the same revision and another user is denied |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-010 — Playback and access test |

### FR-VIDEO-011 — Revisit video history

| Field | Specification |
| --- | --- |
| Description | The system shall let an owner locate past video requests and distinguish available results from incomplete work. |
| Actor | Educator |
| Preconditions | Signed in |
| Input | Project and status filter |
| Processing | Order job records with settings, stage and result availability |
| Expected output | Private video history |
| Alternative flow | Retry eligible failed job after cost check |
| Error conditions | Missing output or deleted project |
| Priority | Must |
| Acceptance criteria | AC-VIDEO-011 — Reopening lists pending and failed states without presenting them as downloadable files |
| Implementation phase | Phase 14 |
| Verification method | TC-VIDEO-011 — History scenario test |
