# Chapter 8 — AI and RAG Methodology

**Method draft · 18 pages planned.** [Master index](thesis-master-index.md)

## Representation and retrieval
The proposed pipeline maps text blocks to sections and physical pages before segmentation. Each chunk retains a path back to those pages. An encoder represents chunks and questions in a compatible vector space. Cosine ranking provides candidate passages. Relevance must then be assessed against the actual question and the required conditions of the answer.

## Evidence sufficiency
A passage can discuss the correct dataset but the wrong experimental role. If it identifies training material only, it cannot establish how the method was tested. The response should state this limitation and direct the reader to what is known. This makes abstention an outcome that can be evaluated.

## Attribution and evaluation
Represent each answer as checkable statements tied to a bounded evidence set. Test locator validity separately from semantic support. Evaluate retrieval recall on annotated passages, claim support on returned statements and inappropriate refusal on answerable questions. Freeze tuning choices before examining the held-out set.

**Still required** — Corpus, parameter choices and reviewer labels.
