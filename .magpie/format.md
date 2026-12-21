---
description: File formats for topic docs, folder navigation, citations, archives and the optional glossary.
---

# Format

## Frontmatter

Start authored Markdown modules with YAML, then an H1 for the title. Omit `title`. Use one line per field and bracketed lists. Quote values containing `: ` or starting with a backtick. Originals retain their own format, skills use skill frontmatter, and generated indexes have no frontmatter.

| Field | Where | Meaning |
|---|---|---|
| `description` | All modules | One line, ≤160 characters, no links. Copied into the parent index. |
| `updated` | Docs | Date of last edit, YYYY-MM-DD. |
| `status` | Docs, optional | `draft`, `current` (default) or `superseded`. |
| `superseded-by` | Superseded docs | Root-relative path to the replacement doc. Keep the old doc. |
| `tags` | Docs, optional | Existing [glossary](#glossary) anchors for subjects covered in depth, e.g. `[arr, churn]`. Omit without a glossary. |
| `version` | Package READMEs | Integer. Raise the core version for incompatible changes. |
| `requires` | Extension READMEs | Compatible core version, e.g. `magpie 1`. |
| `format` | `docs/README.md` | Core version the docs follow. Update after migration. |

## READMEs

Each managed folder has a hand-written `README.md`. Keep the header within 15 lines. The docs root gives shared writing rules. Topic folders describe routing, including any subfolder pattern in the description.

```markdown
---
description: Decisions and why they were made. One doc per decision area.
---

# Decisions

[Browse contents](README.magpie.md)

- **Belongs here:** decisions, rationale and rejected alternatives.
- **Not here:** open proposals (see the relevant project).
```

Include the browse link whenever the folder has an index. Omit it for empty folders.

## Docs

Use one topic per doc. Follow the folder's naming pattern, otherwise use kebab-case. Link related topics with root-relative paths, targeting specific sections where useful, e.g. `[Rationale](/docs/decisions/hosting.md#rationale)`. Preserve heading anchors when editing.

```markdown
---
description: How plans are priced and discounted.
updated: 2026-12-19
---

# Pricing model

Discounts are capped at 15% for Q1.[^q4-review]

[^q4-review]: [q4-review.pdf](/sources/2026-12-19/q4-review.pdf) · p. 12 · ingested 2026-12-19
```

## Source footnotes

Cite each sourced claim next to the text it supports. Define each label once at the bottom, linking the original and recording the ingest date. Encode spaces and special characters in link targets. Add a page, sheet, section or timestamp when known and useful.

Use the filename slug without extension. Reuse a label for the same evidence. Add `-2`, `-3` for collisions or different passages. When merging docs, rename conflicting labels and their references together.

## Changed and conflicting facts

- Keep prior values with evidence, e.g. `Due 2027-02-01[^b] (was 2027-01-15[^a])`.
- If the evidence cannot establish which account applies, use a callout.

```markdown
> [!WARNING] Conflict
> Budget is 40k[^a] vs 55k[^b].
```

- After the user resolves it, keep the rejected value and resolution date, e.g. `Budget is 55k[^b] (40k[^a] ruled out on 2026-12-20).`

## Sources

Keep originals unchanged under `sources/YYYY-MM-DD/` by ingest date. Preserve the filename. For collisions, `README.md` or names ending in `.magpie.md`, add `-2`, `-3` before the extension until safe. Reserve any companion text path too.

Give the archive and each date folder a [README](#readmes) with a description, H1 and browse link. If no knowledge was filed, add one reason per file under `## Notes` in the date README.

## Glossary

Follow the [glossary switch](components.md#glossary-switch). When enabled, prefer shared acronyms, ambiguous jargon and metrics with specific definitions. Link people and projects directly to their docs where possible.

Use one H3 per term under alphabetical H2 letter groups, with `## 0-9` first for other initials. Keep headings stable and definitions sourced. Aliases are optional.

```markdown
## A

### ARR

Annual recurring revenue measures the yearly value of active subscriptions.[^q4-review]

- **Also:** recurring revenue
```

When the first entry appears, link `[Browse terms](GLOSSARY.magpie.md)` from the glossary. Link the first useful mention in a doc, e.g. `[ARR](/docs/GLOSSARY.md#arr)`. Leave unclear terms unlinked. Use tags only for in-depth coverage.

## Meta files

Reserve `*.magpie.md` for [derived indexes](mechanics.md#index). Use a sibling `README.magpie.md` for a folder and `GLOSSARY.magpie.md` for glossary entries. Create only nonempty indexes. Start each with the following lines.

```markdown
# <Title> · index

Derived by [mechanics § Index](/.magpie/mechanics.md#index). Rebuild from the underlying files.
```

| Index | Content |
|---|---|
| Docs folder | Under `## Folders`, list linked subfolder READMEs by name with underscore folders last. Show H1, description and recursive doc count. Under `## Docs`, list docs by H1 with description, updated date and any non-current status. Link replacements. |
| Docs root | Same layout. If enabled, list the glossary once at the top under `## Glossary` with its description and term count. |
| Glossary | By letter, link each term to its heading and to the docs that tag it. |
| Archive root | Link date READMEs newest first with original file counts. |
| Archive date | By filename, link each original, any text companion and all citing docs. Show `_nothing filed_` when uncited. |
| Magpie package or module folder | Link each child module by name with its description. For a folder, use its `README.md` as the link target and description source. For non-Markdown files use the first descriptive comment. |

Omit empty sections. Use relative links for children. Example entries follow.

```markdown
- [Projects](projects/README.md) — One folder per project. · 12 docs
- [Pricing model](pricing-model.md) — How plans are priced and discounted. · 2026-12-19
- [review.pdf](review.pdf) → [reference/pricing-model.md](/docs/reference/pricing-model.md)
```

## Size

In `.magpie/` and `docs/`, review files around 300 lines using the [modularity principle](principles.md#2-modularity). Split independently useful sections when they emerge, even earlier. Keep a coherent table or timeline intact. A large folder index calls for reviewing the grouping of its children. The knowledge base glossary and its index are exempt.
