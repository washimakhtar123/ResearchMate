# Chapter 7 — Technology Stack

**Decision draft · 12 pages planned.** [Master index](thesis-master-index.md)

## Selection criteria
A technology choice should be justified by the operation it supports and by what it costs to maintain. The relevant criteria include visibility of evidence, private data handling, reproducible setup, replaceability, resource needs and development effort. A common client and API language may simplify contract maintenance while requiring a separate boundary for Python processing.

## Candidate combinations
The proposed React interface and Express application would coordinate browser interactions. Python would isolate parsing and retrieval. Local vector partitions could make the scope of an index visible to the project team. Their management would also require explicit rebuild, deletion and recovery procedures. A managed alternative should be assessed against those same operations.

## Decision evidence pending
Compare a minimal integration with any proposed orchestration framework on the same retrieval task. Record the intermediate evidence exposed, extra dependencies and handling of errors. Compare video composition paths on caption fidelity, reproducibility and resource consumption. No version or provider has been adopted.

**Still required** — Verified compatibility, licences and adoption decisions.
