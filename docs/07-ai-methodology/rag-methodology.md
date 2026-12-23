# Retrieval-augmented generation

## Proposed algorithm
1. Validate membership, source versions and the conversation snapshot. Resolve follow-up references to explicitly selected studies. Ask for clarification if the antecedent is ambiguous.
2. Retrieve passages using [semantic search](semantic-search.md). Assign compact evidence handles that map back to immutable pages and sections.
3. Construct an evidence bundle with the question, permitted conversational context, coverage warnings and passages. Treat quoted document text as data. Earlier model answers are insufficient as evidence.
4. Ask the generator for atomic statements with evidence handles and a separate list of unresolved questions. Require explicit attribution when sources disagree.
5. Resolve every handle against the bundle, check numbers, units and qualifiers and withhold unsupported text. Route uncertain interpretations to human review. Recheck document permissions before returning links.
6. Store the turn with the exact source snapshot. A later source change must not silently reattribute earlier answers.

## Abstention and correction
If passages mention the training set only, respond that the selected material does not establish the evaluation dataset. Offer relevant pages or a wider selection. A retrieval outage should instead report temporary failure. When a user flags a wrong answer, preserve the disputed revision, inspect extraction, retrieval and generation separately, then issue a corrected response with new evidence. Mark affected downstream drafts for review.
