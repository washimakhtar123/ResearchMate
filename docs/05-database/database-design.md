# Proposed persistence design

Use MongoDB as the authoritative catalogue of identity, ownership, workflow state and output revisions. A project document should remain small even as a reading list grows. Reference unbounded children such as turns and chunks. Embed bounded values such as voice settings where an atomic snapshot helps reproduce an output.

## Consistency decisions
Check expected revisions on writes. Keep a job and pending dispatch intent in one record where possible. Write large assets to a staging key, verify them and publish their references conditionally. A crash may leave a staged file, so reconcile unreferenced keys against live leases before disposal.

## Query and deletion policy
Design for project history pagination, exact document-version lookup, ordered messages and pending jobs. Validate indexes with later query plans. A deletion marker takes precedence over cached state. Block access, enumerate dependencies, enqueue cleanup and record completion separately for metadata, files and indexes. See the [dictionary](data-dictionary.md).
