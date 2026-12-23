# Embedding and publication method

For each eligible chunk, supply the selected encoder with its text and, where evaluated, a heading prefix. Use a fixed preprocessing and model revision for both query and document representations, respecting any distinct query and passage instructions. Batch within measured memory limits. Record rejected or truncated input explicitly.

A sentence encoder would map each span to a numeric vector. For cosine retrieval, divide each nonzero vector by its Euclidean length. Reject nonfinite, zero-length or wrong-dimensional results. A batch failure must leave the prior active index intact.

Write vectors and chunk identifiers into a staged private partition. Check that every eligible chunk appears exactly once, then publish the manifest. Model changes require a fresh compatible index before switching readers. Compare rebuild duration and missing-span counts during later trials. See [vector storage](../05-database/vector-storage-design.md).
