---
description: Terms used in Magpie’s instructions, from source files and topic docs to skills and flows.
---

# Magpie glossary

This page defines Magpie’s own vocabulary. The [optional knowledge base glossary](components.md#glossary-switch) defines terms from your sources. Only `docs/GLOSSARY.md` enables that feature.

## A

### Alias

Another name for the same term. For example, “annual recurring revenue” and “ARR” can share one [glossary entry](format.md#glossary).

### Anchor

The part of a link after `#` that identifies a section. In `glossary.md#source`, the anchor points to [Source](#source).

### Archive pending

A source has been processed but its original is still in the inbox. Its citations point there until the [archive step](mechanics.md#archive) can finish safely.

## B

### Backlink

A link in the archive index from an original to a doc that cites it. It answers “Which docs used this file?”

## C

### Citation

A [footnote](format.md#source-footnotes) connecting a claim to its source. A page, sheet, section or timestamp can pinpoint the evidence.

### Claim

A statement a reader can check against evidence, such as “The board approved a 15% cap.” One source can support claims across several docs.

### Component

A part of Magpie with a distinct job, such as the inbox or source archive. See [components](components.md) for their responsibilities.

### Conflict

Two accounts disagree and the available evidence cannot settle which applies. Different values for different periods can both be true. See [changed and conflicting facts](format.md#changed-and-conflicting-facts).

### Core

The instructions in `.magpie/` that an agent can follow with file tools alone.

## D

### Doc

A Markdown file in `docs/` that holds knowledge about a topic. A [README](#readme) explains a folder and an [index](#index) lists its contents.

### Duplicate

An input with the same content as another file. Two different reports that repeat a claim are separate sources. Their shared claim can be [merged](#merge) once.

## E

### Effective date

When a decision, value or rule starts to apply. A policy filed in March may have taken effect in January. Use the effective date to answer [historical questions](ask.md).

### Extension

An optional package that adds capabilities or performs steps of a flow. The [core](#core) works independently of extensions.

## F

### Flow

Instructions for completing a task. For example, the [ingest flow](ingest.md) explains how to turn incoming files into sourced docs. A [skill](#skill) provides a way to invoke it.

### Frontmatter

The YAML block at the start of an authored Markdown file. It records fields such as `description`, `updated` and `status`. See [field definitions](format.md#frontmatter).

## I

### Inbox

The `inbox/` folder where incoming files wait for processing. Files may remain there with a reported reason, such as an unreadable format.

### Index

A list built from existing files or entries to help readers find them. A folder index lists children. An archive index also shows [backlinks](#backlink).

### Ingest

Read a source, identify useful claims, route them to topics, merge and cite them, then archive the original. See [ingest](ingest.md).

### Ingest date

When Magpie filed a source. This date appears in its citation and determines its archive folder. The [effective date](#effective-date) may be earlier or later.

## K

### Knowledge base

The linked collection of docs under [docs/](/docs/README.md). Readers browse it by topic or use [ask](ask.md) to retrieve evidence.

## M

### Mechanics

The [shared operations](mechanics.md) used across flows, including reading files, archiving originals, rebuilding indexes and checking links.

### Merge

Incorporate evidence into an existing doc. A claim can gain a second independent citation without repeating its text. Preserve earlier values and unresolved conflicts. See [merge rules](ingest.md#merge).

### Meta file

A derived Markdown file ending in `.magpie.md` that stores an [index](#index). For example, `README.magpie.md` can be rebuilt from a folder’s contents. See [meta files](format.md#meta-files).

### Module

A unit with one responsibility and a short description. It starts as a file and can [grow into a folder](principles.md#2-modularity) with a README as its entry point.

## R

### README

The hand-written entry point to a folder. In the knowledge base it describes what belongs there and links to the folder index when one exists.

### Reprocessing

Revisiting an [archived original](ingest.md#reprocessing) to extract or correct knowledge as needs change. [Reprocessability](principles.md#10-reprocessability) depends on retaining the complete source.

### Route

Choose where a claim belongs using folder rules and existing topics. A single meeting can feed a decision doc and several project docs. See [routing](ingest.md#route).

## S

### Skill

An entry point that lets an agent run a flow. For example, the [ask skill](/.agents/skills/ask/SKILL.md) connects Claude Code’s `/ask` command to the [ask flow](ask.md).

### Source

An original file supplied as evidence, such as a meeting transcript or spreadsheet. Its content stays intact even when Magpie summarises it across several docs.

### Source archive

The `sources/` tree where Magpie keeps originals by ingest date. [Citations](#citation) lead to originals and [backlinks](#backlink) lead back to docs.

### Status

A doc’s state in its frontmatter. A `draft` is provisional, `current` is the default, and `superseded` identifies a historical doc whose replacement is linked via `superseded-by`.

## T

### Tag

A glossary anchor in a doc’s `tags` field. It identifies a subject the doc covers in depth. A passing mention can use an ordinary link.

### Topic

The subject a doc covers, such as partner discounts. Several sources can contribute to one topic, and a single source can cover several topics.

### Triage

Temporary placement for sourced material that fits no existing folder. [Triage docs](/docs/_triage/README.md) record why placement was unclear so [restructure](restructure.md) can revisit it.
