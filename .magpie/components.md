---
description: What each part of Magpie owns and how to enable the optional glossary.
---

# Components

| Component | Responsibility |
|---|---|
| Inbox | `inbox/` holds incoming files until [ingest](ingest.md) has accounted for them. |
| Knowledge base | [docs/](/docs/README.md) holds topic documents. Each folder's README defines what belongs there. |
| Triage | [docs/_triage/](/docs/_triage/README.md) keeps sourced material that needs a better home. Review it with [restructure](restructure.md). |
| Source archive | [Originals](format.md#sources) live in `sources/` after filing. Footnotes point to them and the archive index links back. |
| Indexes | [Meta files](format.md#meta-files) list children, terms and citations. Rebuild them from the files they describe. |
| Glossary (optional) | [Shared definitions](format.md#glossary) and aliases connect terms to documents that cover them in depth. |

## Glossary switch

The presence of `docs/GLOSSARY.md` enables the knowledge base glossary. The [Magpie glossary](glossary.md) remains available either way.

- **Absent** — keep definitions in the relevant topic docs. Skip term links, tags, glossary indexes and glossary checks. Never create the glossary during ordinary processing.
- **Enable on request** — create a [doc](format.md#docs) titled `Glossary`. Start empty or move sourced definitions there, retaining their footnotes. [Refresh the indexes](mechanics.md#index).
- **Disable on request** — first move useful definitions and citations to their topics. Retarget incoming links, remove glossary tags and retire the glossary and its index. Rebuild affected indexes. If the file vanished unexpectedly and references remain, report them before removing anything.

## How the instructions fit together

The [processing model](processing.md) explains how raw information becomes knowledge. [Flows](README.md) describe how to carry out each task. The [format](format.md) defines what to write. [Mechanics](mechanics.md) covers shared file operations and checks. [Shared skills](/.agents/skills/) point to the same flows that an agent can read directly. The `.claude` symlink points to `.agents`.
