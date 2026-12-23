# ResearchMate contributor instructions

## Start every phase with context
1. Read [AGENTS.md](AGENTS.md), [PROJECT_STATUS.md](PROJECT_STATUS.md) and [ROADMAP.md](ROADMAP.md) before starting each development phase.
2. Review existing implementation, documentation, references relevant to the task and working-tree changes before editing. Preserve user work.
3. Work only within the phase and scope requested by the user. Phase 0 is documentation only. Do not initialize applications, services or dependencies during planning.
4. Preserve previously completed functionality and document any intentional behavior change.

## Engineering and reproducibility
5. Keep code modular, readable and maintainable. Assign clear ownership to service interfaces.
6. Follow existing folder and naming conventions. Use the numbered documentation directories and stable requirement IDs.
7. Update documentation alongside implementation, including affected diagrams, contracts and operational notes.
8. Explain every new dependency, its purpose, integration point, alternatives and trade-offs using the [library template](docs/templates/library-documentation-template.md).
9. Record the actual installation commands and environment variable names, purpose, scope and safe defaults. Distinguish proposed procedures from tested ones.
10. Provide Windows PowerShell setup instructions with working directory, verification, troubleshooting and shutdown.

## Privacy and verification
11. Never commit API keys, passwords, private credentials or private references. Keep sample configuration free of working secrets. Review logs, test fixtures and captures before sharing.
12. Validate input and enforce account isolation across projects, files, vector retrieval, background jobs, exports, caches and media. Test access again after revocation.
13. Add appropriate positive, negative and regression tests for implemented functionality.
14. Run relevant available tests and report actual commands, environment, outcomes, failures and blocked checks.
15. Never claim untested functionality is working. Label documentary inspection separately from execution.

## Academic and phase records
16. Use professional, understandable academic English. Preserve source locators and label inferred research gaps as questions for wider verification.
17. Maintain the [traceability matrix](docs/02-requirements/requirements-traceability-matrix.md) from requirements through implementation paths to cases and observed evidence.
18. Update [CHANGELOG.md](CHANGELOG.md) after meaningful changes.
19. Update [PROJECT_STATUS.md](PROJECT_STATUS.md) after phase progress, including limitations and pending items.
20. Create a phase completion report in docs/16-phase-reports using the [phase template](docs/templates/phase-report-template.md).
21. Update affected thesis chapters, progress tracker, source mapping and registers alongside implementation.
22. Record decisions and reasoning in [DECISIONS.md](DECISIONS.md) and unresolved issues in [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md). Use an architecture decision record for substantial changes.
23. Avoid unnecessary dependencies and unrelated refactoring.
24. Never fabricate screenshots, citations, testing results, performance figures, participant feedback, credentials or approvals.
25. Keep proposed, implemented, tested, verified and future work distinct. A tested feature can have a failing result. Verification requires evidence of the applicable acceptance criteria.
26. Stop at the requested phase boundary. Never proceed automatically to the next phase.
27. Do not commit or push changes unless requested by the user.
