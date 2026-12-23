# Conceptual data dictionary

Fields are proposals. Each entity carries an opaque ID, timestamps and revision. User-owned records include ownerId. Project descendants also carry projectId for scoped queries, checked against their parent. A question mark denotes optional data and brackets denote lists. IDs reference internal records, keys locate private objects, counts and physical pages are integers, and times use UTC. Evidence entries bind a claim to a document version, chunk and page range or to a labelled bibliographic record.

Indexes below express logical access paths. Prefix tenant-scoped lookups with ownerId and validate optional fields before applying uniqueness. The paper canonicalKey uses a confirmed normalized identifier plus edition or a provisional local ID when unresolved. Do not merge by title alone.

| Entity | Ownership or parent | Proposed fields | Candidate index | Deletion action |
| --- | --- | --- | --- | --- |
| Users | Self via id | emailKey, passwordHash, verifiedAt?, preferences, state | Unique emailKey | Disable identity, revoke sessions, cascade owned data |
| ResearchProjects | User | title, description?, archivedAt?, state | ownerId + updatedAt | Block children then cascade |
| ResearchPapers | Project | externalIds[], title, authors[], year?, DOI?, abstract?, origin, edition | projectId + canonicalKey unique | Detach saved links and invalidate dependent claims |
| Documents | Project, optional paper | paperId?, version, objectKey, checksum, pageMap, extractionState, indexState | projectId + checksum + version unique | Revoke file, chunks, vectors and dependent content |
| DocumentChunks | Document version | documentId, version, ordinal, pageStart, pageEnd, offsets[], section?, text, policy | documentId + version + policy + ordinal unique | Remove text and vector mappings |
| Embeddings | Chunk | chunkId, modelRevision, dimension, indexRevision, vectorKey | chunkId + modelRevision + indexRevision unique | Retire mapping and rebuild affected index |
| ResearchAnalyses | Project and document | documentId, version, claims[], fields, evidence[], reviewState | projectId + documentId + revision | Invalidate downstream claims and review exports |
| ChatSessions | Project | sourceVersions[], title, lastTurnAt | projectId + lastTurnAt | Remove turns and context snapshots |
| Messages | Chat session | sessionId, sequence, role, body, evidence[], status | sessionId + sequence unique | Remove turn and invalidate dependent context |
| Comparisons | Project | studyIds[], analysisRevisions[], cells[], compatibility, exportKey? | projectId + updatedAt | Revoke report and flag related syntheses |
| ResearchGaps | Project | comparisonId?, sourceVersions[], limitations[], question, counterevidence[], reviewState | projectId + reviewState | Withdraw suggestions and dependent drafts |
| LiteratureReviews | Project | themes[], claimRefs[], body, citationIds[], exportKey? | projectId + updatedAt | Purge revisions and exports, retain independent citations |
| Citations | Project and paper | paperId, metadataSnapshot, style, citationKey, verificationState | projectId + citationKey unique | Invalidate live reference lists and dependent exports |
| Presentations | Project | sourceVersions[], theme, slideCount, outline[], assetKeys[], exportKey? | projectId + updatedAt | Delete deck and unshared assets |
| VideoJobs | Project | jobId, brief, storyboardRevision, stage, manifestKey?, approvalState | jobId unique | Cancel active work and withdraw linked video |
| GeneratedVideos | Video job | videoJobId, objectKey, duration, subtitleKey, sourceVersions[], status | videoJobId + revision unique | Revoke stream and remove media and captions |
| SavedItems | Project | kind, targetId, targetRevision?, page?, label | projectId + kind + targetId + page + targetRevision unique | Remove shortcut only |
| Sessions | User | tokenDigest, purpose, expiresAt, consumedAt?, revokedAt? | Unique tokenDigest and expiry index | Revoke before expiry cleanup |
| Notes | Project | targetId?, page?, text, revision | projectId + targetId | Remove text and note history |
| ActivityEvents | Project | kind, targetId, occurredAt | projectId + occurredAt + id | Purge event or redact deleted target |
| Jobs | Project | operation, requestKey, inputRevision, attempt, intent, leaseUntil?, state, costReservation | ownerId + operation + requestKey unique | Cancel, release reservation and clean scratch files |
| Diagrams | Project | sourceVersions[], nodes[], edges[], description, exportKey? | projectId + updatedAt | Revoke export and flag dependent slides or scenes |
