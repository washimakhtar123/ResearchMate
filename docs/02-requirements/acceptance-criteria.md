# Acceptance register

Proposed scenarios for the [catalogue](functional-requirements.md). For each case exercise the ordinary path, the stated alternative and at least one listed error. Record actual observations under the corresponding TC identifier. Quality gates use the [NFR targets](non-functional-requirements.md). No checks have been executed against software.

| Criterion | Given | When testing | Then require |
| --- | --- | --- | --- |
| AC-AUTH-001 | Signed out | Register account | Two submissions for the same normalized address yield at most one identity |
| AC-AUTH-002 | Pending account | Verify email | Replaying a used link never reactivates an account |
| AC-AUTH-003 | Verified account | Sign in | A valid login opens only that account and invalid input issues no session |
| AC-AUTH-004 | Session issued | End and expire sessions | Both logout and simulated expiry deny the next private read |
| AC-AUTH-005 | Signed out | Recover password | After reset the old password and old sessions fail and the new password works |
| AC-AUTH-006 | Active account | Edit profile | Reload shows accepted name and owner changes are refused |
| AC-AUTH-007 | Two accounts with private records | Isolate accounts | A second account cannot list, read, edit, export or delete the first account’s objects |
| AC-WORK-001 | Signed in | Manage projects | Rename survives refresh, archive is reversible and deletion blocks reads |
| AC-WORK-002 | Writable project | Save papers and bookmarks | Repeated save creates one link and reopening a bookmark restores position |
| AC-WORK-003 | Owned project | Reopen research history | Paging a fixed history never repeats entries or opens deleted content |
| AC-WORK-004 | Owned paper or project | Manage personal notes | Stale edits preserve the newer note and deletion removes it from the list |
| AC-WORK-005 | Completed owned output | Retain generated outputs | A saved draft opens the same revision and a withdrawn result cannot be fetched |
| AC-SEARCH-001 | Signed in | Search by topic or keywords | Both modes preserve query and return matching fixture IDs without duplicate DOIs |
| AC-SEARCH-002 | Selected result | Inspect bibliographic metadata | A record without DOI retains author order and never gains a synthetic DOI |
| AC-SEARCH-003 | Active query | Filter results | Boundary years are included and excluded authors stay absent |
| AC-SEARCH-004 | Seed paper | Discover related studies | Seed never appears as a related result and the basis is visible |
| AC-SEARCH-005 | Writable project and selected record | Save discovery result | Saved metadata can be reopened without implying full-text access |
| AC-PDF-001 | Writable project | Accept single and batch uploads | A valid single file queues once and a mixed batch reports each failure separately |
| AC-PDF-002 | Validated file | Extract page text | Blank pages preserve numbering and a wholly unreadable file never becomes ready |
| AC-PDF-003 | Extracted pages | Identify metadata and sections | A known heading links to its first page and a conflict stays flagged |
| AC-PDF-004 | Readable page ranges | Chunk documents | Every retained span resolves to the correct version and original page range |
| AC-PDF-005 | Authorized document | View original PDF | A locator opens the matching physical page and invalid pages show a recoverable error |
| AC-ANA-001 | Readable version | Summarize at two depths | Short mode presents a synopsis and detailed mode separates methods and findings with evidence |
| AC-ANA-002 | Readable study | Extract purpose | A study that gives an aim without a problem leaves the latter unreported |
| AC-ANA-003 | Methods evidence available | Explain study design | A named dataset and algorithm map to distinct supporting spans without assuming a split |
| AC-ANA-004 | Readable study | Report findings and boundaries | An author conclusion stays separate from measured results and missing limitations remain unknown |
| AC-ANA-005 | Ready analysis | Explain key terms | A defined term links to its occurrence and an undefined abbreviation stays uncertain |
| AC-RAG-001 | Chunk manifest available | Index evidence | Partial or mismatched indexes are never selected for retrieval |
| AC-RAG-002 | Selected indexed papers | Retrieve relevant context | Excluded documents never appear even when their semantic score is higher |
| AC-RAG-003 | Authorized retrieved context | Answer with citations | Each factual sentence resolves to a selected passage and invented handles are suppressed |
| AC-RAG-004 | Question within an active session | Abstain on weak evidence | An unanswerable fixture gets no invented result and an outage has a distinct error |
| AC-RAG-005 | Owned project with indexed documents | Persist multi-document chat | A resumed two-paper thread preserves attribution and removed sources cannot enter later prompts |
| AC-CMP-001 | Owned analyses ready | Select studies | Two versions of one study alone cannot satisfy the distinct-study rule |
| AC-CMP-002 | Valid selection | Align research designs | Each populated design cell links to its own study and absent values stay blank with a reason |
| AC-CMP-003 | Aligned studies | Compare outcomes critically | A mismatched evaluation split prevents a winner claim and retains both limitations |
| AC-CMP-004 | Saved matrix | Export comparison | Opening the report reproduces the selected studies, caveats and citations |
| AC-GAP-001 | Selected readable studies | Collect limitations | An inferred omission is never attributed to an author |
| AC-GAP-002 | Limitation register available | Suggest possible gaps | Each suggestion identifies its source set and requires wider literature verification |
| AC-GAP-003 | Supported suggestion | Plan future study | A proposed topic links to a limitation and includes a wider search step without asserting novelty |
| AC-LIT-001 | Selected supported material | Draft thematic review | An isolated study cannot produce a temporal trend and each synthesis has sources |
| AC-LIT-002 | Saved draft | Revise review | Changing a numerical claim invalidates its previous verification state |
| AC-LIT-003 | Selected records | Format citations | Approved reference fixtures match both selected styles and duplicates resolve consistently |
| AC-LIT-004 | Reviewed revision | Export references and review | BibTeX entries parse with unique keys and document citations resolve to bibliography entries |
| AC-VIS-001 | Reviewed method | Plot method workflow | An annotated workflow preserves ordering and explicitly flags uncertain edges |
| AC-VIS-002 | Relevant procedure or system description | Visualize algorithm and architecture | Each view distinguishes decisions from data movement and omits fabricated links |
| AC-VIS-003 | Reviewed graph | Export diagram | Export preserves labels, directions and attribution without executable content |
| AC-PRES-001 | Reviewed paper | Plan a deck | An accepted count includes references and changing theme preserves ordering |
| AC-PRES-002 | Accepted outline | Populate evidence slides | A qualitative paper gains no invented numeric chart and a quantitative axis retains units |
| AC-PRES-003 | Reviewed slides | Export presentation | Reopened deck has requested count, readable content and matching references |
| AC-VIDEO-001 | Writable project | Choose input and controls | Both input paths retain selected controls and a video upload is refused before processing |
| AC-VIDEO-002 | Accepted brief | Understand content and extract concepts | An unsupported topic pauses before scripting and each retained concept has evidence |
| AC-VIDEO-003 | Confirmed concepts | Draft educational script | A reviewer can inspect the passage behind each claim and block an inaccurate draft |
| AC-VIDEO-004 | Reviewed script | Create storyboard and plan scenes | Every narration segment maps to a scene and planned intervals fit the selected budget |
| AC-VIDEO-005 | Reviewed scene plan | Generate visual assets | Unapproved assets cannot enter composition and schematic labels match reviewed concepts |
| AC-VIDEO-006 | Approved script | Synthesize narration | A changed line invalidates its old audio and a missing clip blocks render |
| AC-VIDEO-007 | Measured narration | Generate subtitles | Cues cover all spoken segments in order and end within the audio timeline |
| AC-VIDEO-008 | Approved scene assets | Compose animation and transitions | Transitions preserve readable captions and no required scene disappears |
| AC-VIDEO-009 | Valid composition | Render in background | Duplicate submission produces one published result and broken media stays hidden |
| AC-VIDEO-010 | Ready owned video | Preview and download | Preview and download resolve to the same revision and another user is denied |
| AC-VIDEO-011 | Signed in | Revisit video history | Reopening lists pending and failed states without presenting them as downloadable files |
