# magpie-doc

Drop files into [inbox/](inbox/) and ask your agent to file them into a [sourced knowledge base](docs/README.md). Magpie works with file tools alone.

The [shared skills](.agents/skills/) live in `.agents/skills/`. Claude Code uses the same files through the `.claude` symlink. The commands below use Claude Code syntax. Agents without skill support can follow the flows in the [Magpie entry point](.magpie/README.md).

| Command | What it does |
|---|---|
| `/ingest` | Read inbox files, merge facts by topic, cite sources and archive originals. |
| `/ask Why did we choose this hosting provider?` | Answer from the knowledge base with citations and gaps in the evidence. |
| `/health` | Inspect the knowledge base without changing files. Use `/health fix` to repair findings. |
| `/split <path>` | Propose a split for a growing [module](.magpie/principles.md#2-modularity), doc or crowded folder. |
| `/restructure` | Plan layout changes, repair links or review triage. |

Browse the [index](docs/README.magpie.md). Folder READMEs guide filing. To merge or remove a populated folder, ask for a restructure while its files are still available.

See the [processing model](.magpie/processing.md) for a worked example, [components](.magpie/components.md) for the optional glossary and [principles](.magpie/principles.md) for the design rationale.
