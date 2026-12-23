# Proposed API conventions

Use a versioned REST boundary between browser and application. Send JSON for structured data, multipart bodies for PDFs and authorized streams for large outputs. Route identifiers select a resource. The server resolves identity and ownership independently. Internal services receive constrained task grants.

## Resource and response rules
Return a stable ID and revision for each persisted object. Use opaque cursors with a deterministic time and ID order. Bind list cursors to the active filters. Require a revision precondition on changes to notes, drafts and storyboards. A conflicting edit should preserve both the saved revision and the user's unsent changes.

Use 200 for reads, 201 for immediate creation and 202 for admitted background work with a status location. Distinguish invalid input, unauthenticated access, unavailable objects, conflicting revisions, oversized files, throttling and temporary outages. Return an explicit insufficient-evidence result for an answered request with no support. The [error policy](../04-architecture/error-handling-strategy.md) distinguishes this from operational failure.

## Example exchange
A client submits two PDF parts under one project. The server returns one document receipt and one rejection with a field-level reason. Repeating the request with the same key must return those receipts. A later status read distinguishes readable pages from index readiness. Never infer successful processing from admission alone.
