---
description: Inspect knowledge quality and navigation, then repair findings on request.
---

# Health

`/health` inspects and reports without editing. With `/health fix` or an explicit repair request, also apply the repairs below.

## 1. Check

Run the [read-only checks](mechanics.md#check) across the knowledge base before rebuilding anything. Compare existing indexes with the tree. Capture missing or moved paths for [restructure](restructure.md). Include the scope of any checks you couldn't finish.

## 2. Find

| Finding | What to look for | Action |
|---|---|---|
| `CONFLICT` | Open [conflict callouts](format.md#changed-and-conflicting-facts) outside code examples | Show both claims and sources. |
| `LARGE` | Docs, READMEs or indexes over the [soft limit](format.md#size) | Suggest [split](split.md) with paths and line counts. |
| `TRIAGE` | Docs in `docs/_triage/` | List last update dates and suggest [restructure](restructure.md). |
| `UNUSED-TERM` | Only with a glossary, terms with no incoming doc links or tags, excluding generated indexes | Search for the term and its aliases. |

## Repairs

Fix unambiguous in-place issues. Link an unused term where the meaning clearly matches. Leave unmentioned terms alone. For conflicts, read the originals and ask the user which value applies. Preserve unresolved callouts.

Leave moves and splits to their own flows. Defer rebuilding indexes that still contain clues to unexplained moves. [Finish edits](mechanics.md#finish-edits) for repaired files and refresh other stale indexes where safe. Report fixes separately from unresolved findings.
