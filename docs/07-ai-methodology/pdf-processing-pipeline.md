# PDF processing and evidence preservation

1. Admit each file independently under an authorized project. Inspect type, length, structure and protection state in quarantine. Retain an immutable version identity for accepted material.
2. Read metadata and page blocks in a bounded parser process. Keep the original bytes separate from derived text. Number physical pages from one and store printed labels independently.
3. Estimate reading order using block positions and column boundaries. Preserve raw offsets or a mapping where whitespace and hyphens are normalized. Suppress recurring headers only when their positions and repeated text support that decision.
4. Infer heading ranges from layout and section patterns. Record uncertainty. Keep table captions, units and associated rows together where possible. Flag unsupported equations or scans instead of inventing text.
5. Record usable pages, exclusions and warnings. Allow inspection of partial text with coverage warnings. Stop automated analysis when nothing is readable. Chunking and index publication have their own checks.

A cover page can make printed page 4 the fifth physical page. A citation must open the fifth page and may also display the printed label. Inspect this distinction with [Figure 6](../14-diagrams/06-dfd-level-2.md).
