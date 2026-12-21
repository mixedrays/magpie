---
description: Read inbox files, extract useful information, merge by topic and archive the originals.
---

# Ingest

Read [the knowledge base rules](/docs/README.md) and check the [glossary switch](components.md#glossary-switch). Process one source at a time so later sources see earlier edits. See the [processing model](processing.md) for a worked example.

## Receive and inspect

Follow [Read](mechanics.md#read) for inbox files. Continue with each ready source.

## Clean and extract

Ignore formatting noise, greetings and repetition while reading. Leave the original unchanged. Keep decisions and rationale, requirements, figures and units, dates, roles, actions with owners and deadlines, processes, definitions, risks and open questions. Keep each claim’s qualifications and source location with it.

## Route

Classify each piece by its purpose and topic. One source can feed several destinations.

1. Follow folder descriptions and **Belongs here** / **Not here** rules from the root. Check the folder index and actual files, including changes made earlier in this run.
2. Search across docs for distinctive names and phrases. Prefer an existing topic wherever it lives. Follow `superseded-by` when looking for its current doc.
3. For a new topic, follow the folder's naming pattern. Create a [folder README](format.md#readmes) if the pattern calls for a new subfolder. If nothing fits, use one doc per source in [triage](/docs/_triage/README.md) and explain why.

## Transform

Choose a form that fits the destination. Include a decision’s rationale or an action’s owner and due date when the source gives them. Comparable figures may fit a table. Translate or summarise as needed. Preserve scope, conditions and uncertainty. Link a meeting record to the topics it updated.

## Merge

Integrate each piece into its destination. Read the existing doc before editing or create a [topic doc](format.md#docs) if needed. Before treating claims as equivalent, compare their scope, conditions, dates and approval status to [preserve their meaning](principles.md#5-fidelity).

| Evidence | Action |
|---|---|
| Same claim and evidence | Skip repetition. Repair incomplete citations from interrupted runs. |
| Independent evidence strengthens an existing claim | Add a [citation](principles.md#4-traceability) to the existing claim once. Keep the wording unless the evidence changes its meaning. |
| New detail | Add it to the relevant section without rewriting unrelated material. |
| Value changed over time | Use effective dates or explicit replacement language. Keep earlier values as history, even if they arrived later. |
| Unclear which account applies | Preserve both in a [conflict callout](format.md#changed-and-conflicting-facts). |
| Entire doc explicitly replaced | Keep it, mark it superseded and link to the replacement via [frontmatter](format.md#frontmatter). |

Ingestion order never establishes which fact is current. Cite each new or changed fact using [source footnotes](format.md#source-footnotes).

With the [glossary](format.md#glossary) enabled, merge useful shared definitions there using the same evidence rules. Check aliases before adding a term. Never guess a definition.

## Verify and archive

Before archiving, compare the filed claims with the original. Check that useful details reached their destinations, citations support the wording, and earlier values and conflicts remain visible. Correct omissions and misinterpretations.

[Archive](mechanics.md#archive) each processed source, including files with nothing new. After the batch, [finish edits](mechanics.md#finish-edits). Account for every input and verify that each archived original links back to its docs or has a note.

Report sources and docs affected, conflicts, triage, glossary changes if any, and anything left in the inbox with reasons. Flag oversized docs for [health](health.md).

## Reprocessing

When asked to revisit archived material, read the selected originals in place and follow the steps from [extraction](#clean-and-extract) through verification for the requested purpose. Reuse the archive paths and original ingest dates. Skip the archive move. If a previously uncited source now supports a claim, update its archive note to reflect the change. [Refresh affected indexes and check the result](mechanics.md#finish-edits). Report what changed, including any sources you could not verify.
