# Proposed AI evaluation protocol

Select permitted studies spanning layouts, topics, methods, ambiguous language and missing evidence. Group related editions together and split by study into development and held-out sets. Freeze questions, relevant spans, unanswerable labels, scoring rules and configuration before evaluation. Record exclusions, selection bias and model revisions.

| Question | Measure and denominator | Comparator or diagnostic |
| --- | --- | --- |
| Is the right text extracted? | Correctly located labelled spans divided by all annotated spans | Inspect column order and physical page alignment |
| Is evidence retrieved? | Recall at k equals relevant spans in first k divided by all relevant spans for that question | Compare exact-term retrieval and semantic retrieval with identical masks |
| Are answers grounded? | Supported factual claims divided by all returned factual claims | Inspect contradiction, omission, invented detail and wrong attribution separately |
| Does the system know when to abstain? | Correct abstentions divided by unanswerable questions | Also report unwarranted abstentions on answerable questions |
| Do citations work? | Resolvable permitted locators divided by displayed locators | Score relevance separately and track uncited factual claims |
| Are educational outputs faithful? | Supported narrated or displayed claims divided by all substantive claims reviewed | Review captions, diagrams, slide units and caveats independently |

Have two reviewers independently label support and resolve disagreements with source pages. Record initial agreement and adjudication. Report per-study results, sample sizes and uncertainty, distinguishing service errors from abstentions. Empty denominators are undefined. Keep held-out examples out of prompt tuning. Compare results with the [proposed quality gates](../02-requirements/non-functional-requirements.md) only after execution.
