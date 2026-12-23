# Private file storage

Separate quarantine, accepted originals, temporary job assets and released exports. Assign opaque object keys under server-controlled ownership boundaries. Keep user filenames as escaped display metadata. Store size, content type, checksum, revision, owner, lifecycle state and expiry alongside each reference.

An upload moves through validation before becoming readable. A render is written privately, inspected and then associated with a completed manifest. Stream files through an ownership-checking route so a revoked object cannot be fetched through a previously copied path. Never expose public object listings.

For deletion, remove serving rights and invalidate caches before scheduling original, derivative, preview, subtitle and scratch cleanup. Record failed deletions for reconciliation. Test a restore against a revocation ledger before admitting reads. Host, capacity, retention periods and external copy handling remain [open decisions](../../OPEN_QUESTIONS.md).
