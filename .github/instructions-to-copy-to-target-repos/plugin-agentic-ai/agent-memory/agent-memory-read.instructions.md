---
applyTo: "**"
---

# Read the agent memory before you plan or change code

This repo keeps a durable **agent memory** under `agent-memory\`, committed alongside the code. It holds what a future reader cannot recover from the implementation itself:

- **Knowledge base**: current facts the code does not state, such as the product's purpose and audience, accounts and their purposes, and production resource identities.
- **Design memory**: the **why** behind shipped designs: which decisions were made and why, which alternatives were rejected, and which constraints or non-goals shaped the result.
- **Bots**: the rules, routines, and state of the automated bots.
- **Outside memory in repo**: an index of other repo folders agents may need, such as reports, marketing material, experiments, human docs, and media.

Memory complements the repository. The source code, tests, configuration, and repository documentation remain authoritative for **what** the system currently does and **how** it is structured. Do not use memory as a substitute for reading them, and do not rely on a memory entry that merely restates facts visible in the repository.

## Start at the main map

If `agent-memory\index.md` exists, start there. Read it directly (you can grep it too; it is committed in this repo). It has four rows: knowledge base, design memory, bots, and outside memory in repo. Follow every row whose **When to read** matches your task, and only those. Every index below it works the same way: scan its table and open only the matching rows.

If `agent-memory\` exists without `index.md`, it predates this layout. Read what is there, and suggest the `agent-memory-init` skill to repair the structure.

## Before you plan or change code: design memory

1. Open `agent-memory\design\index.md`. It lists `global` and each team or area.
2. Always read `agent-memory\design\global\index.md`: its notes and designs apply org-wide. Then choose the team areas the task touches from their **When to read**. If the task spans several areas, read each.
3. In each chosen area's `index.md`, read its sections in order:
   - **Memory notes**: open `memory-notes.md`, read every row, and apply the rows whose **When to read** matches what you are about to plan or change.
   - **Design summaries**: open only the `Summary_<name>.md` entries whose **When to read** matches, including cross-team entries under `agent-memory\design\cross-team\`. Use them for design intent and decision context, then verify current implementation details in the repository.
   - **Core docs** (if present): `projectBrief.md` for the area's purpose and context, and `systemPatterns.md` for durable intent, constraints, and hazards. Verify anything observable in code against the code instead of treating memory as authoritative.

## When the task depends on current facts: knowledge base

1. Open `agent-memory\knowledge-base\index.md` and choose the topics whose **When to read** matches.
2. Open each chosen topic's `index.md` (and a sub-topic's `index.md` when it matches), then read only the files that match your task. For a resources catalog, load only the guides your task needs.
3. Knowledge files link to code or config for anything defined there, such as routes, limits, prices, and settings. Follow the link and trust the code. If a knowledge fact conflicts with code or live evidence, say so and propose a correction to the owner; do not edit the knowledge base without the owner's approval.

## Bots and other repo folders

- **Bots**: when the work involves an automated bot or its output, open `agent-memory\bots\index.md`, then the bot group's `index.md`, then the bot's `rules.md` and the group's shared knowledge it links.
- **Outside memory in repo**: when the task needs material from other repo folders, open `agent-memory\outside-memory-in-repo\index.md` to find the right folder. Folder-specific rules still apply; for example, read `human-docs\` only when the user explicitly asks.

## Name your sources

Name which memory entries informed your plan and the context they added, so the rationale and facts you relied on are explicit.

A change often spans more than one component or layer. If yours touches only one, confirm whether the others also need updating.

> Companion pieces: `agent-memory-store` (the note-capture instruction that pairs with this one), `docs.instructions.md` (writing conventions for `agent-memory\`), and the agentic-ai plugin's skills: `agent-memory-summary` and `agent-memory-drift` (record and validate design summaries) and `agent-memory-init` (scaffold or repair this structure).
