---
applyTo: "agent-memory/**,human-docs/**"
---

# Write the agent memory (and `human-docs\`)

> **Do not touch `human-docs\` unless the user explicitly asks.** On its own initiative the agent must **not read, review, open, or write** anything under `human-docs\`: it is long-form, human-facing narrative that bloats the agent's context. Skip it in searches, audits, refactors, ramp-ups, and routine doc updates. The `human-docs\` conventions below apply **only after** the user has explicitly asked you to work on a `human-docs\` file. (`agent-memory\` is different: it is written for the agent and may be read freely and updated under the rules below.)

When writing or editing any doc under `agent-memory\` or `human-docs\`:

- **Always reference files and folders by their full path from the project root.** Example: write `src\<module>\<area>\<file>.ext`, not `<file>.ext`, not `<area>\<file>.ext`, and not a language's dotted/module form. A reader must be able to copy the path and find the file without guessing where it lives.
- Use **Windows-style backslash** separators in these root-relative paths.
- For installed third-party tools, give a **locatable hint** (where the binary or install lives) rather than a bare tool name, when the reader may need to find it.
- For generated artifacts (templates, build output, produced media), give the **real on-disk location** rather than a vague label.
- **Exceptions — keep these as written:**
  - Genuine code identifiers: entry-point literals and real `import` / `from ... import` (or equivalent) statements inside code blocks.
  - Real shell invocations of a tool, e.g. `<tool> run --json`.
  - Markdown link targets `[text](path)` must stay forward-slash (they are URLs). Links between memory files are relative, e.g. `./design/index.md`.
  - ASCII tree diagrams may keep forward-slash directory indicators.

**The split is by audience:** `agent-memory\` is written to be read by the **coding agent** (keep it short and high-signal); `human-docs\` is written to be read by **humans** (may be narrative). Read or update `human-docs\` **only when the user explicitly asks**.

## The `agent-memory\` structure

```
agent-memory/
├── index.md                  # main map: exactly four rows
├── knowledge-base/           # current facts and their reasons: index.md, one folder per topic, each with index.md
├── design/                   # feature designs and decision notes: index.md, global/, <team>/, cross-team/
├── bots/                     # bot groups: index.md, <group>/index.md, <group>/<bot>/rules.md
└── outside-memory-in-repo/   # index.md of other repo folders agents may need
```

- **Index rule:** every folder that holds memory has its own `index.md` from day one, and its parent index links to it. An index describes only the kind of content of its direct children, with a generic **When to read**, never an enumeration of grandchildren. Adding a topic, team, bot, or folder updates only its immediate parent index, never the main map. Exceptions: `design\cross-team\` (linked from each owning team's index), a bot's folder (entry point `rules.md`), and a bot group's `Shared\` folder.
- **Cross-links:** link to the exact file you mean, so every reader lands on the same file; a hop through an index leaves the choice of file to the reader. Link to an index only when you mean the whole area or topic. When you move or rename a file, fix every link to it in the same change, then check that every relative link under `agent-memory\` still resolves.
- **Index tables:** main map `Area | Entry point | What it holds | When to read`; knowledge base `Topic | Index | What it holds | When to read`; knowledge topic `File | What it holds | When to read`; design `Area | Index | What it owns | When to read`; bots `Group | Index | What it holds | When to read`; bot group `Bot | Job | Folder | When to read` plus a **Shared knowledge** section; outside memory `Folder | What it holds | When to read` with repo-root-relative paths.
- **Design area index** (`design\global\index.md`, `design\<team>\index.md`): sections in this order: `## Memory notes` (links `./memory-notes.md`), optional `## Core docs` (`projectBrief.md`, `systemPatterns.md`), and `## Design summaries` (`Entry | Title | Date | Summary | When to read`). Design memory holds each feature's design and decisions, and the memory notes: a design summary records the design and decisions of one specific feature as it shipped (written from its spec and plan with the `agent-memory-summary` skill) and may link to the knowledge base; a memory note records a single decision with its reason, scoped by **When to read**.
- **Knowledge content rule:** a knowledge file holds how things are now, and why: broad, cross-feature, self-contained current facts with their reasons, the reasoning the code cannot show (purpose, audience, positioning, accounts and their purposes, resource identities, operational interpretation). It never links to a design summary. Anything defined in code or config (routes, limits, prices, settings) is linked, not copied. Never write secret values. Coding agents keep it true as part of their work: when your change makes a fact wrong, or you find a fact that conflicts with the code or the live behavior, fix it in the same change without asking for approval first; the pull request review is the check. Automated bots only read it and report a wrong fact instead of editing it. Keep the topic index current when a file is added, renamed, or removed. A resources catalog is a topic like any other: its `index.md` routes to subject subfolders, each with its own `index.md`, where catalog files (resource identities, purpose, access) and the interpretation guides for the same resources sit side by side; keep no copies of live state, dependency maps, or verification history.
- **Bots** merge changes only to their own folder and never edit `knowledge-base\`. `Shared\`, every index outside `knowledge-base\`, and `design\` are merged by the owner.
- **New `memory-notes.md`:** create it on the first approved note with a `# Memory Notes` heading, one line saying the rows hold non-inferable rationale scoped by **When to read**, and the table header `| Date | Note | When to read | Confidence |`. Make sure the area's `index.md` starts with a `## Memory notes` section that links it. If no area fits, ask the user which area owns the note; a new area needs its own `index.md` and a row in `design\index.md`.

Full rules and index templates: the agentic-ai plugin's [`references/agent-memory-structure.md`](https://github.com/LiorZivi/ZiviDevelopmentMarketplace/blob/main/plugins/agentic-ai/references/agent-memory-structure.md). The plugin's `agent-memory-init` skill scaffolds this structure and repairs gaps.
