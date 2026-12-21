---
description: Ten principles for organising knowledge, preserving its meaning and maintaining it safely.
---

# Principles

Use these principles when a flow leaves a decision open. They apply to Magpie’s instructions and the knowledge base it maintains. When priorities compete, preserve evidence and meaning first, then improve organisation and efficiency.

## Structure

### 1. Linkability

Readers should be able to follow links from the [knowledge base](/docs/README.md) to a topic, then to the original evidence. The reverse route matters too. An archive entry shows which docs rely on a source.

### 2. Modularity

Start each [module](glossary.md#module) as one file. This applies to instructions in `.magpie/` and topics in `docs/`. Keep the file together while readers usually need the whole thing. When it grows into sections that readers use independently, [split it](split.md) into a folder with the same base name.

For example, [mechanics.md](mechanics.md) can start as one file. If archiving and checking grow into substantial procedures, the same module could look like this (other procedures omitted).

```text
mechanics/
├── README.md
├── README.magpie.md
├── archive.md
└── check.md
```

The folder’s `README.md` takes over the original file’s purpose and introduces the shared context. Its [generated index](format.md#meta-files) lists the parts. A reader who needs only the checks can go straight to `check.md`. Apply the same rule to each part as it grows.

Optional components should be removable without losing the ability to file or retrieve knowledge.

### 3. Single canonical home

Maintain each claim in one place, even when several sources support it. A meeting record can say when a decision happened and link to the decision doc for the rationale. A later correction then has one place to land.

Apply the same rule to Magpie itself. Flows link to shared rules in the [format](format.md) or [mechanics](mechanics.md). Indexes can be rebuilt from the tree, headings and descriptions.

## Knowledge integrity

### 4. Traceability

Readers should be able to verify each claim against the original evidence. Keep originals intact and [cite the relevant passage](format.md#source-footnotes) as precisely as possible. Retain independent evidence that strengthens a claim. A report quoting another report adds no independent confirmation.

### 5. Fidelity

Preserve meaning when summarising, translating, merging or moving text. Keep scope, conditions and uncertainty visible. Distinguish recorded facts from inferences.

For example, “The team proposed a 15% discount for European customers next quarter, pending approval” loses essential information if shortened to “Customers will get 15% off.”

### 6. Temporal awareness

Distinguish when a claim applied, when its source was written, when Magpie filed it and when the doc was edited. Use [effective dates](glossary.md#effective-date) to place earlier values in context. Two rates for different periods can both be correct. Preserve a [conflict](format.md#changed-and-conflicting-facts) when the evidence cannot establish which rate applied.

## Operation

### 7. Idempotency

Repeating a completed operation with unchanged inputs should leave the knowledge base unchanged. A retry should finish missing work without duplicating claims, citations or archive notes. Rebuilding an unchanged index should produce identical content. Leave `updated` alone when the doc has no edits.

### 8. Progressive disclosure

Give readers enough information to choose what to open next. A README explains a folder’s purpose, its index points to topics, and a claim’s citation leads to the evidence. Keep the agent’s entry point small too. Load the relevant flow and follow its links as needed.

### 9. Minimal intervention

Make the smallest change that fully handles the task. Preserve unrelated text, established terminology and human decisions. A new deadline usually calls for a local edit with its history and citation. Leave broader reorganisation to [split](split.md) or [restructure](restructure.md).

### 10. Reprocessability

Keep the original source intact so a future reader can ask a different question of it. A summary captures what mattered at the time. When needs change, [reprocess the original](ingest.md#reprocessing) to recover details the summary left out.
