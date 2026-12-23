# Vector index lifecycle

Propose a private partition per owner, project and document version for the prototype. A manifest records embedding family, revision, dimension, normalization, chunk policy and a mapping from local vector keys to chunk IDs. The embedding collection stores this metadata. Numerical arrays belong in the index store.

Build a new partition off the active path. Check dimensions, distinct keys and coverage against the chunk manifest. Publish by changing the active pointer after validation. During a question, search only authorized partitions using compatible embeddings, merge results and recheck active ownership before loading text.

Small partitions may cost more to open for large source sets. Measure startup time, memory and retrieval recall before consolidating. Revocation removes a partition from the eligible set immediately. Remove files and mappings asynchronously and rebuild from the surviving source if recovery is necessary.
