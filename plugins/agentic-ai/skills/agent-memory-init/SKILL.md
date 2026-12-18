---
name: agent-memory-init
description: "Scaffold the agent-memory structure in a repo that has none (the main map plus the knowledge-base, design, bots, and outside-memory-in-repo indexes), or audit an existing agent-memory folder against that structure and repair gaps with approval: folders without an index, indexes missing from their parent, broken relative links, design indexes missing their required sections, notes stored in the knowledge base, and older layouts. Use whenever someone wants to set up, initialize, bootstrap, or scaffold agent memory, add a design area, or check, audit, lint, or fix the memory layout, e.g. 'set up agent memory in this repo', 'init the agent-memory folder', 'audit the memory structure', 'are all memory indexes linked', 'repair the agent-memory indexes'. Do not use it to write design summaries (agent-memory-summary), capture memory notes (the agent-memory-notes-write instruction), check a summary against code (agent-memory-summary-drift), or write knowledge-base facts."
---

# Agent Memory Init

Create the agent-memory structure in a new repo, or audit an existing one and fix its gaps with the user's approval. This skill works on **structure only**: folders, indexes, index sections, and links. It never writes knowledge-base facts, design notes, or design summaries.

**Source of truth:** read [`../../references/agent-memory-structure.md`](../../references/agent-memory-structure.md) in full before either mode. Every file this skill creates uses its tree, index tables, and section order exactly, and every audit check below comes from it.

## Mode detection

- No `agent-memory\` folder, or an empty one → **Mode A (scaffold)**.
- `agent-memory\` exists with content → **Mode B (audit and repair)**. If the user asked to scaffold, run Mode B and offer to create only what is missing.
- The user asks to add one design area, knowledge topic, or bot group → run **Seed one area** (below), then the Mode B checks on what changed.

## Mode A: scaffold

1. **Survey the repo.** List the top-level folders and read their READMEs when present. Note:
   - non-code folders that hold material agents may need (reports, research, marketing material, experiments, human docs, media, design assets). Skip source code, tests, build output, dependency folders, dot-folders such as `.github\`, and `agent-memory\` itself;
   - any automated bots or agent automations, and where their rules or prompts live;
   - existing team or area boundaries, which suggest design areas.
2. **Ask the user** (one short batch):
   - Does the repo have, or plan, automated bots? If yes, which groups (for example business bots and social-persona automations)? If no, leave out the Bots row and `bots\` until the first bot.
   - Confirm the proposed **outside-memory-in-repo** rows (folder, what it holds, when to read).
   - Optionally: design team areas to seed now, and knowledge topics to seed now. Both can be added later.
3. **Create the files** from the reference's templates, never overwriting an existing file:
   - `agent-memory\index.md`: the main map with its four rows (three without bots).
   - `agent-memory\knowledge-base\index.md`: the intro and an empty `Topic | Index | What it holds | When to read` table (`_(none yet)_`), plus any topics the user named, each seeded as below.
   - `agent-memory\design\index.md`: the `Area | Index | What it owns | When to read` table with the Global row, plus a row per team area the user named.
   - `agent-memory\design\global\index.md` with the fixed sections (`## Memory notes`, `## Design summaries` with `_(none yet)_`), and `agent-memory\design\global\memory-notes.md` with the standard empty notes table.
   - `agent-memory\bots\index.md` (only with bots): one row per group the user named, and each group's `index.md` with an empty `Bot | Job | Folder | When to read` table and a `## Shared knowledge` section. Do not write bot rules.
   - `agent-memory\outside-memory-in-repo\index.md`: the confirmed rows, with repo-root-relative folder paths.
4. **Point to the instructions.** Plugins cannot ship auto-applying instructions. Tell the user to copy `agent-memory-read.instructions.md`, `agent-memory-notes-write.instructions.md`, and `agent-memory-write.instructions.md` from the marketplace repo folder `.github\instructions-to-copy-to-target-repos\plugin-agentic-ai\agent-memory\` into this repo's `.github\instructions\` (for example `.github\instructions\plugin-agentic-ai\agent-memory\`). Check first whether they are already there.
5. **Verify** by running the Mode B checks on the result, then hand off.

## Seed one area

Used by Mode A, by Mode B fixes, and on request. Confirm the name with the user first (kebab-case folder, display name for the row), and describe the area's kind of content, not its future files.

- **Design area** → `agent-memory\design\<team>\index.md` (fixed sections; add `## Core docs` only when the user supplies `projectBrief.md` or `systemPatterns.md`), `memory-notes.md` (standard empty table), and one row in `agent-memory\design\index.md`.
- **Knowledge topic** → `agent-memory\knowledge-base\<topic>\index.md` (a one-sentence scope and an empty `File | What it holds | When to read` table) and one row in `agent-memory\knowledge-base\index.md`. A sub-topic gets its own `index.md` and a row in its topic index. Do not write facts; coding agents add them as part of their work.
- **Bot group** → `agent-memory\bots\<group>\index.md` and one row in `agent-memory\bots\index.md`. If `bots\` does not exist yet, also create `bots\index.md` and add the Bots row to the main map.

## Mode B: audit and repair

Run every check, then report before changing anything.

1. **Main map.** `agent-memory\index.md` exists and has exactly the four rows (Knowledge base, Design memory, Bots, Outside memory in repo; Bots may be absent in a repo without bots), each linking its sub-map. Extra rows for topics, teams, bots, or folders are findings.
2. **Unexpected entries.** Anything directly under `agent-memory\` other than `index.md` and the four area folders, such as an older layout with team folders or a `memory-notes.md` at the root. Propose its destination in the new tree.
3. **Folders without an index.** Every folder that holds memory has an `index.md`, except the reference's entry-point exceptions: `design\cross-team\`, a bot's folder (needs `rules.md`), and a bot group's `Shared\`.
4. **Indexes missing from their parent.** Each `index.md` is linked from its immediate parent index. Files in the exception folders are linked from their designated index: each cross-team summary from at least one team index, and each bot's `rules.md` and each `Shared\` file from the group index.
5. **Indexes that skip a level.** An index links only its direct children (plus `../cross-team/` summaries from a team index). A link to a grandchild means the index enumerates content it should only describe.
6. **Broken relative links.** Every relative markdown link in every file under `agent-memory\` resolves to an existing file or folder (ignore `#anchors`, `http(s):`, and `mailto:`). Compare paths case-sensitively against the files git tracks: a Windows disk hides a wrong-case link that is broken on GitHub. Report the file, the link text, and the target.
7. **Design area indexes.** Each `design\global\index.md` and `design\<team>\index.md` has `## Memory notes` linking an existing `./memory-notes.md`, optional `## Core docs`, then `## Design summaries` with the `Entry | Title | Date | Summary | When to read` table, in that order. Every `Summary_*.md` in the area is registered in its table, and every cross-team summary is registered by each owning team.
8. **Design content in the knowledge base.** Under `knowledge-base\`: a `memory-notes.md`, a `Summary_*.md`, a `Date | Note | When to read | Confidence` table, a record of one feature's design and decisions, or a link to a design summary. The reasons behind current facts belong in the knowledge base and are not findings. Propose moving notes to the owning area's `design\<area>\memory-notes.md` and a feature's design to the owning area's design summaries. Report a link to a design summary so the knowledge file can state the fact and its reason itself; this skill does not write that fact.
9. **Secrets.** Anything that looks like a secret value (connection string, key, token, password) anywhere under `agent-memory\`. Report the file and line only; never print the value.

**Report** one table: `Check | Path | Finding | Proposed fix`, grouped by check, with a count per check. Then ask the user which fixes to apply: all, a chosen subset, or none.

**Apply only approved fixes:**

- Create missing indexes and sections from the reference templates; add missing rows to parent indexes; fix links whose target clearly moved.
- Move folders and files with `git mv` so history is kept. Never delete content; flag anything that would be lost.
- For notes or feature designs found in the knowledge base, move them only after the user confirms the owning area; never rewrite their text.
- For secrets, tell the user to remove the value and rotate it; do not edit or echo it.
- Re-run all checks after the fixes and report what remains.

## Hand off

List every file created, moved, or edited, the remaining findings, and (in Mode A) the instruction-copy reminder. Leave everything **uncommitted** for the user to review.

## Rules

- Never overwrite an existing file; add missing sections or rows in place.
- Never invent teams, topics, bots, folders, or descriptions. Propose, then confirm with the user.
- Never write knowledge-base facts, design notes, design summaries, or bot rules. Those belong to coding agents as part of their work, the `agent-memory-notes-write` instruction, the `agent-memory-summary` skill, and the bots.
- Keep each index describing only the kind of content of its children, so later additions update only the immediate parent index.
