# Quality requirements and measurement plan

Every threshold below is a proposed design target. Baselines, environment, sample size beyond the pilot and feasibility remain unconfirmed. Phase denotes first design or implementation responsibility. Retest integrated behavior in Phase 16 and hosting after Phase 17 setup. Count failed attempts, report missing observations and never infer compliance from design review.

| ID | Quality | Proposed acceptance target | Verification protocol | Phase |
| --- | --- | --- | --- | --- |
| NFR-PERF-001 | Performance | P95 below 2 seconds for project list reads over 200 requests with 10 concurrent sessions and fixed data, excluding uploads and model calls | Replay workload, publish host, dataset and percentiles | 4 |
| NFR-REL-001 | Reliability | Zero duplicate published outputs across 20 duplicate deliveries of each job type | Replay messages and compare artifact identities | 6 |
| NFR-SCALE-001 | Scalability | Doubling render backlog must keep workspace P95 within 25% of idle-worker baseline at fixed request rate | Compare paired load runs and log queue depth | 15 |
| NFR-USE-001 | Usability | At least four of five consenting pilot participants save and reopen a paper without intervention | Observe a fixed task and record prompts separately | 5 |
| NFR-ACC-001 | Accessibility | All primary flows operable by keyboard with visible focus, named controls and captioned narrated output | Manual keyboard, screen reader and subtitle walkthrough | 2 |
| NFR-MAINT-001 | Maintainability | Every external integration has a documented interface, fixture and failure test before integration sign-off | Inspect adapter inventory and change one fixture | 15 |
| NFR-SEC-001 | Authentication | Zero accepted private requests with expired, revoked or missing sessions in the authorization matrix | Replay each case at protected routes | 3 |
| NFR-PRIV-001 | Data privacy | Zero cross-account disclosures across records, caches, retrieval, files and logs in paired-user fixtures | Seed distinguishing text and inspect responses and traces | 3 |
| NFR-FILE-001 | File security | All malformed, oversized and disallowed fixtures blocked before downstream generation | Exercise boundary and mixed-batch fixtures | 6 |
| NFR-AVAIL-001 | Availability | At least 99% successful one-minute probes during an agreed demonstration window including worker interruption | Record successful and scheduled workspace probes, count missing probes as failures | 17 |
| NFR-AI-001 | AI accuracy | At least 90% supported atomic factual claims and 90% abstention on unanswerable cases on held-out material | Double review a frozen set, report denominators and disagreements | 8 |
| NFR-TRACE-001 | Citation traceability | 100% of displayed source locators resolve to permitted source versions on the audit corpus | Follow every locator and score semantic support separately | 7 |
| NFR-COST-001 | API cost management | Zero new paid calls admitted after the configured budget is exhausted, including retries | Simulate competing reservations at the cap | 5 |
| NFR-RET-001 | Data retention | Deny access immediately on deletion and remove active derivatives within a proposed 24 hours, backup expiry undecided | Use controlled clock and reconciliation inventory | 4 |
| NFR-REC-001 | Failure recovery | Within 10 minutes of worker restoration every interrupted fixture resumes or exposes an actionable failure | Interrupt each stage and inspect checkpoint recovery | 6 |
