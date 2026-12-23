# Chunk boundaries and passage identity

Partition a document into sections and ordered paragraphs. Accumulate adjacent paragraphs until adding the next would exceed a configurable token budget. Prefer sentence boundaries for long paragraphs. For very long spans, use a bounded sliding window with a positive step. Keep overlap smaller than the window and avoid overlap across unrelated sections.

For a window of W tokens and overlap O, advance by W minus O tokens. A 100-token teaching example with windows of 40 and overlap 10 yields spans 1–40, 31–70 and 61–100. These are illustrative values. The shared words should count once when building evidence.

Assign stable IDs from document version, policy revision and span ordinal. Store page-offset pairs for cross-page spans and retain original heading paths. Check coverage against readable text, allowing only documented exclusions. Compare candidate sizes on retrieval recall, duplication, context length and citation precision before selecting defaults.
