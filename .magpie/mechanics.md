---
description: Shared file operations for reading, archiving, rebuilding indexes and checking the result.
---

# Mechanics

## Read

List non-hidden files recursively in `inbox/`. Work on one file at a time. Read in its native format, in sections, pages or sheets as needed. Check for visual content before calling a scan blank.

- **Duplicate** — confirm identical content against an archived original or an earlier inbox file. Name and size alone are insufficient. Process one copy, leave extra copies in place and identify the match.
- **Unreadable or partial** — leave it in place and report what could not be read.
- **Empty** — archive with a note.
- **Ready** — read the whole source before filing. Choose a safe [archive path](format.md#sources) for citations.

## Archive

After filing, verify that the source still matches what you read and that the destination is free. If the source changed, reconcile the affected claims before proceeding. Never overwrite another file.

Move the original unchanged to the planned path. Verify the destination and update any temporary references. Create missing [archive READMEs and notes](format.md#sources). On [retry](principles.md#7-idempotency), check for an existing note for that original before adding one.

If the environment cannot move an original safely, leave it in place. Cite its actual inbox path with `archive pending` and report it. On retry, check existing citations and finish the move and link updates without filing the same facts twice.

## Index

Rebuild only affected [meta files](format.md#meta-files) from the current tree. Compare old indexes with the tree before replacing them. Preserve evidence of unexplained moves or missing docs for [restructure](restructure.md).

- Refresh changed folders and ancestors whose counts changed.
- Refresh source backlinks when citations or doc paths change, including after a split.
- If enabled, refresh glossary indexes when entries, tags or tagged paths change.
- Rebuild each affected index in full, skipping unchanged output. Retire empty indexes. Keep each README or glossary browse link in sync with its index.

## Check

Inspect without editing. Check changed files and incoming links, or the whole knowledge base for [health](health.md). Report specific paths and what failed.

- [Frontmatter](format.md#frontmatter), H1s, dates, status and replacement paths are valid. The docs format matches the core version.
- Every doc is reachable from the root. Index entries, descriptions, counts and backlinks match actual files. Links and anchors resolve.
- Sourced claims have defined footnotes pointing to the correct originals. Check the evidence for changed claims. Flag pending archives and uncited originals without notes.
- If enabled, [glossary](format.md#glossary) entries are unique, ordered and defined. Tags resolve to terms. Missing optional files alone are fine.

## Finish edits

Keep descriptions accurate. Set `updated` to today only on docs actually changed. [Index](#index), then [check](#check). Correct problems introduced by this operation and recheck affected files. Report remaining issues or incomplete checks, especially when evidence or tools are missing.
