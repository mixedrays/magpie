---
description: Split a growing instruction module, topic doc or crowded folder while preserving content and links.
---

# Split

1. Read the whole target of `/split <path>`. Apply the [modularity principle](principles.md#2-modularity) and [size guidance](format.md#size). For a file, group sections by what readers need together. For a README or its index, group the folder’s children. If there is no natural split, explain why and leave it intact.
2. Show the proposed paths and contents. Get confirmation before moving anything.
3. Turn `topic.md` into `topic/README.md` with the original purpose, a short overview and a link to the folder index. Give each subtopic its own file and description. For a crowded folder, create subfolders with [READMEs](format.md#readmes) and move the grouped files.
4. Preserve the content according to its role.
   - In `.magpie/`, keep shared instructions in the README and each procedure in one child file. Preserve step order and dependencies. Link directly to the procedure wherever a flow needs it.
   - In `docs/`, preserve wording, facts, conflicts and footnotes. Give each [doc](format.md#docs) the definitions its footnotes use, applicable status, replacement path and tags. Keep useful glossary links.
5. Point general links to the new README and section links to the file and anchor that now hold the text. Update relative links inside moved files, skill references and `superseded-by` paths. Verify all content and links before retiring the old path.
6. [Finish edits](mechanics.md#finish-edits), including the parent and new folder indexes. Report new paths, sizes and repaired links.
