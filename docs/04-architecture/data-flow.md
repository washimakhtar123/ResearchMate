# Data flow and evidence lineage

## From record to answer
A discovery query leaves the project only as permitted search terms. Normalized results enter a reading list after selection. A PDF follows a separate validation path into private storage. An optional paper link records the edition. Extraction produces ordered pages and chunks, then the embedding stage builds a versioned private index.

For a question, resolve account, project and selected versions first. Retrieve matching chunk IDs, verify their scope again and fetch text. The response stores the source IDs, page ranges and section names used in each answer. Missing passages must trigger review or abstention.

## From answer to teaching material
Freeze a reviewed selection of claims and sources for each output revision. Reuse this snapshot for comparisons, literature reviews, diagrams, presentations and scripts. A render manifest additionally references audio, image and caption revisions. Mark derivatives stale when upstream material changes. Revocation blocks dependent reads immediately.

The [context flow](../14-diagrams/04-dfd-level-0.md) expands into [major processes](../14-diagrams/05-dfd-level-1.md) and [document processing](../14-diagrams/06-dfd-level-2.md).
