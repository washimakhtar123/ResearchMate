# Relationships and ownership invariants

| Parent | Relationship | Constraint |
| --- | --- | --- |
| User | One to many projects and sessions | A disabled identity cannot start work |
| Project | One to many papers, notes, events, jobs and outputs | References cannot cross project or account boundaries |
| Paper | Zero to many document versions and citation variants | A document may instead be unlinked while metadata is unresolved |
| Document | One to many chunks and analyses | A ready chunk belongs to exactly one source version |
| Chunk | Zero to many embedding revisions | Only one active index revision per search snapshot |
| Chat session | Ordered messages referencing many source chunks | Resolve permissions again on each turn |
| Analysis | Many to many comparisons, gaps and reviews | Store version lists and per-claim links |
| Review | Many to many citations | Check citation identity on revision and export |
| Job | Optional video-specific job with zero or more historical video revisions | At most one published artifact per logical revision |
| Saved item | Typed reference to one owned target | Removing a bookmark must leave its target intact |

On project removal, invalidate all dependent reads first. Delete derived text and files when any required source is withdrawn unless the output is rebuilt from remaining authorized material. Preserve a minimal cleanup receipt under the agreed retention policy.
