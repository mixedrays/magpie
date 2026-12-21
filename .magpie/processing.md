---
description: How Magpie turns a single source into useful, verifiable knowledge across several topics.
---

# Processing model

Imagine a crate of freshly picked apples. Wash off the dirt, remove the leaves and twigs, then sort the fruit by size, colour and condition. Pack the best-looking apples for sale and turn the small ones into juice. The intended use determines how to prepare each apple.

One [source](glossary.md#source) is like one crate. A transcript might contain a decision, a deadline and a useful definition. Each deserves its own treatment and destination.

## Nine stages

These are decisions the agent makes during [ingest](ingest.md). It can combine stages in one pass without creating intermediate files.

| Stage | Apples | Information |
|---|---|---|
| 1. Receive | Accept the harvested fruit. | Identify incoming files in the inbox. |
| 2. Inspect | Check the contents of each crate. | Check for duplicates and confirm the whole source is readable. |
| 3. Clean | Wash off dirt. | Read past formatting noise such as repeated page headers. |
| 4. Extract | Remove leaves and twigs. | Select useful claims with their context and evidence. |
| 5. Classify | Sort fruit by intended use. | Identify what each piece represents and where it belongs. |
| 6. Transform | Pack some apples whole and mash others. | Choose a useful form, such as a decision with rationale, an action with an owner or a table of figures. |
| 7. Integrate | Add each product to the right stock. | Merge each piece into its topic, cite the source and link related docs. |
| 8. Verify | Check the finished batches. | Compare the result with the original for meaning, coverage and accuracy. |
| 9. Archive | Keep the harvest record. | Preserve the complete original and link it back to the docs it informed. |

## One transcript, several destinations

> Thanks, everyone. We approved a 15% cap on Atlas partner discounts from 1 March 2027 to protect margins. Lina will update the price sheet by 25 February 2027.

| Extracted information | Destination | What the reader sees |
|---|---|---|
| Approved policy and rationale | [Decisions](/docs/decisions/README.md) | Atlas partner discounts are capped at 15% from 1 March 2027 to protect margins. |
| Assigned work | [Projects](/docs/projects/README.md) | Lina to update the Atlas price sheet by 25 February 2027. |

Both entries cite the same transcript. The project task can link to the decision for the policy details. The greeting stays in the original. Verification catches mistakes such as applying the cap to all customers or treating Lina’s deadline as the policy’s effective date.

## Reprocessing

An apple becomes purée only once. Magpie keeps the original transcript intact, including material left out of the first pass. If a team later needs a history of action assignments, it can [revisit archived sources](ingest.md#reprocessing) and recover details that earlier summaries omitted.
