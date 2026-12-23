# Semantic retrieval strategy

Resolve the active project and selected document versions before searching. Encode the question under the same compatible policy used for each eligible partition. Cosine similarity is the dot product divided by the product of vector lengths. With unit vectors, the dot product gives the same ordering.

Retrieve a bounded candidate list from each eligible partition. Merge compatible scores, collapse repeated overlap, retain document diversity for multi-paper questions and inspect nearby spans when a result depends on a heading or qualifier. Respect a fixed context budget. A lexical baseline should test whether exact names and uncommon abbreviations are missed.

## Selection example
A question asks which dataset was used for testing. A high-scoring sentence may only describe training. A passage naming the evaluation split is stronger evidence. Record why a passage was selected and leave the test set unresolved if no passage identifies it. Calibrate candidate count and relevance cutoff on development questions only.
