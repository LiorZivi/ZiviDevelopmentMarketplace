# Agent memory structure

The single source of truth for how a repo lays out its `agent-memory\` folder. The agentic-ai plugin's instructions (`agent-memory-read`, `agent-memory-notes-write`, `agent-memory-write`) and skills (`agent-memory-summary`, `agent-memory-summary-drift`, `agent-memory-init`) all follow this document. It is generic: the example topics, teams, and bot groups below are illustrative, and each repo fills in its own.

## The tree

```
agent-memory/
├── index.md                        # main map: exactly four rows
├── knowledge-base/                 # current facts and their reasons (how things are now, and why)
│   ├── index.md                    # Topic | Index | What it holds | When to read
│   ├── product/                    # example topic
│   │   ├── index.md                # File | What it holds | When to read
│   │   └── overview.md
│   ├── production/                 # example topic: a resources catalog
│   │   ├── index.md                # routes to subject subfolders
│   │   └── platform/               # example subject: catalog files and guides side by side
│   │       └── index.md
│   ├── accounts/                   # example topic
│   │   └── index.md
│   └── social/                     # example topic with a sub-topic
│       ├── index.md
│       └── personas/
│           └── index.md
├── design/                         # design memory: feature designs and decision notes
│   ├── index.md                    # Area | Index | What it owns | When to read
│   ├── global/                     # org-wide, no single owning team
│   │   ├── index.md
│   │   ├── memory-notes.md
│   │   └── Summary_<name>.md
│   ├── <team>/
│   │   ├── index.md
│   │   ├── memory-notes.md
│   │   ├── projectBrief.md         # optional
│   │   ├── systemPatterns.md       # optional
│   │   └── Summary_<name>.md
│   └── cross-team/                 # no index; linked from each owning team's index
│       └── Summary_<name>.md
├── bots/                           # automated bots
│   ├── index.md                    # Group | Index | What it holds | When to read
│   └── <group>/                    # e.g. team/ (business bots), social/ (persona automations)
│       ├── index.md                # Bot | Job | Folder | When to read, plus Shared knowledge
│       ├── Shared/                 # knowledge every bot in the group reads
│       └── <bot>/
│           └── rules.md            # the bot's entry point
└── outside-memory-in-repo/
    └── index.md                    # Folder | What it holds | When to read
```

## The index rule

- Every folder that holds memory has its own `index.md` from day one, and its parent index links to it.
- An index describes only the **kind** of content of its direct children, with a generic **When to read**. It never enumerates grandchildren.
- So adding a topic, team, bot, or folder updates only its immediate parent index, never the main map.
- Entry-point exceptions, where the parent index links the files directly instead of a child `index.md`:
  - `design\cross-team\`: each summary is linked from the index of every owning team.
  - `bots\<group>\<bot>\`: the entry point is `rules.md`, linked from the group index.
  - `bots\<group>\Shared\`: its files are linked from the group index's **Shared knowledge** section.
- Index links are relative and use forward slashes (`./design/index.md`). Prose uses root-relative Windows paths (`agent-memory\design\index.md`).
- Folder names are lowercase kebab-case unless the repo already uses another name for a group (such as `Shared\`).

## Cross-links

- Link to the exact file you mean, so every reader lands on the same file. A hop through an index leaves the choice of file to the reader, and two agents can choose differently.
- Link to an index only when you mean the whole area or topic.
- When you move or rename a file, fix every link to it in the same change, then check that every relative link under `agent-memory\` still resolves.

## Main map: `agent-memory\index.md`

Exactly these four rows. Do not add rows for topics, teams, bots, or folders. A repo with no bots may leave out the Bots row and folder until its first bot; adding them is the only change the main map ever needs.

```markdown
# Agent memory

Start here. Follow every row whose When to read matches your task, and only those.

| Area | Entry point | What it holds | When to read |
|------|-------------|---------------|--------------|
| Knowledge base | [knowledge-base/index.md](./knowledge-base/index.md) | Current facts and their reasons (how things are now, and why) about the product, production resources and identities, accounts, and channels. | Before production work (investigations, deployments, configuration changes) and any work that depends on current facts the code does not state. |
| Design memory | [design/index.md](./design/index.md) | Design summaries (the design and decisions of one shipped feature each), and notes on single decisions and their reasons. | Before planning or changing code. |
| Bots | [bots/index.md](./bots/index.md) | Rules, routines, and state of the automated bots. | When work involves the bots or their output. |
| Outside memory in repo | [outside-memory-in-repo/index.md](./outside-memory-in-repo/index.md) | Other repo folders outside agent-memory: reports, marketing material, experiments, human docs, media. | When the task needs material from those folders. |
```

## Knowledge base: `agent-memory\knowledge-base\`

### Knowledge-base index

```markdown
# Knowledge base

How things are now, and why: current facts and the reasons the code cannot show. Open the topics whose When to read matches your task.

| Topic | Index | What it holds | When to read |
|-------|-------|---------------|--------------|
| Product | [product/index.md](./product/index.md) | What the product is, who it serves, and what it offers. | Before writing about the product or changing user-facing flows. |
```

### Topic index: `knowledge-base\<topic>\index.md`

One subfolder per topic. A topic may have sub-topics, each a subfolder with its own `index.md` listed as a row here.

```markdown
# <Topic>

<One sentence: what this topic covers.>

| File | What it holds | When to read |
|------|---------------|--------------|
| [overview.md](./overview.md) | <kind of fact> | <generic trigger> |
| [personas/index.md](./personas/index.md) | <kind of sub-topic> | <generic trigger> |
```

### Knowledge content rule

- Holds how things are now, **and why**: broad, cross-feature, self-contained current facts with their reasons, the reasoning the code cannot show. Typical facts: purpose, audience, positioning, accounts and their purposes, resource identities, and operational interpretation.
- Self-contained: a knowledge file states each fact and its reason itself and never links to a design summary. A design summary may link to the knowledge base, never the other way around.
- Anything defined in code or config (routes, limits, prices, settings) is **linked**, not copied.
- Never secret values: no connection strings, keys, tokens, or passwords.
- Coding agents keep it true as part of their work. When a change makes a fact wrong, or an agent finds a fact that conflicts with the code or the live behavior, the agent fixes the knowledge base in the same change, without asking for approval first; the pull request review is the check.
- Automated bots only read it. A bot reports a wrong fact instead of editing it.
- Keep the topic index row current when a file is added, renamed, or removed.
- One feature's design and decisions belong in a design summary, and a single decision scoped to a task in a memory note, both under `design\`.
- A resources catalog (for example production resources) is just a topic: its `index.md` routes to subject subfolders (sub-topics), each with its own `index.md`. In a subfolder, catalog files (identities, purpose, access method) and the interpretation guides for the same resources sit side by side, so an investigation finds both. Load guides selectively. No copies of live state, no code dependency maps, no verification history.

## Design memory: `agent-memory\design\`

Design memory holds each feature's design and decisions, and the memory notes:

- A **design summary** records the design and decisions of one specific feature as it shipped, written from its spec and plan with the `agent-memory-summary` skill. It may link to the knowledge base; the knowledge base never links to it.
- A **memory note** records a single decision with its reason (or a rejected alternative, constraint, or non-goal), scoped by **When to read**. The eligibility gate in `agent-memory-notes-write` applies to every note.
- Broad, cross-feature current facts and their reasons belong in the knowledge base, not here.

### Design index

Lists `global` and each team area.

```markdown
# Design memory

Design summaries and decision notes. Always read Global; then read each area the task touches.

| Area | Index | What it owns | When to read |
|------|-------|--------------|--------------|
| Global | [global/index.md](./global/index.md) | Org-wide designs and notes with no single owning team. | Before any plan or code change. |
| <Team> | [<team>/index.md](./<team>/index.md) | <the components or concerns the team owns> | When work touches <that area>. |
```

### Design area index: `design\global\index.md` and `design\<team>\index.md`

Fixed sections, in this order. **Core docs** is optional; the other two are required.

```markdown
# <Area> design memory

<One sentence: what this area owns.>

## Memory notes

[memory-notes.md](./memory-notes.md): read every row; apply the rows whose When to read matches your task.

## Core docs

- [projectBrief.md](./projectBrief.md): the area's purpose and context.
- [systemPatterns.md](./systemPatterns.md): durable intent, constraints, and hazards.

## Design summaries

| Entry | Title | Date | Summary | When to read |
|-------|-------|------|---------|--------------|
| _(none yet)_ | | | | |
```

- A single-team summary row links `./Summary_<name>.md`. A cross-team summary row links `../cross-team/Summary_<name>.md` from each owning team's index.
- `design\cross-team\` holds summaries owned by two or more teams. It has no index.

### Memory notes: `design\<area>\memory-notes.md`

An index whose content is inline in each row. Agents read the whole table and apply the matching rows. When it grows, promote broad, recurring notes to the area's `systemPatterns.md`.

```markdown
# Memory Notes

Short, durable notes preserving rationale, constraints, non-goals, and other context that cannot be recovered from the repository. Each note is scoped by **When to read** so an agent opens only what is relevant. Companion to `index.md`, which lists the larger design summaries.

| Date | Note | When to read | Confidence |
|------|------|--------------|------------|
```

## Bots: `agent-memory\bots\`

### Bots index

One row per bot group.

```markdown
# Bots

| Group | Index | What it holds | When to read |
|-------|-------|---------------|--------------|
| Team bots | [team/index.md](./team/index.md) | Business bots that run routines for the team. | When work involves a team bot, its routines, or its output. |
| Social bots | [social/index.md](./social/index.md) | Automations that run social-persona profiles. | When work involves a persona automation or its posts. |
```

### Bot group index: `bots\<group>\index.md`

```markdown
# <Group> bots

| Bot | Job | Folder | When to read |
|-----|-----|--------|--------------|
| <Bot> | <one-line job> | [<bot>/rules.md](./<bot>/rules.md) | When work involves <the bot's purpose>. |

## Shared knowledge

- [Shared/<file>.md](./Shared/<file>.md): <what it holds, e.g. an access manual>.
```

- **When to read** describes the bot's purpose in general terms, not specific scenarios.
- A bot's folder entry point is its `rules.md`.
- Bots start at the main map like any agent, then read their group's Shared knowledge and their own folder.

## Outside memory in repo: `agent-memory\outside-memory-in-repo\index.md`

Indexes other repo folders outside `agent-memory\` that agents may need. Folder paths are repo-root-relative.

```markdown
# Outside memory in repo

Other folders in this repo that hold material agents may need. Paths are from the repo root.

| Folder | What it holds | When to read |
|--------|---------------|--------------|
| `research\` | <kind of material> | <generic trigger> |
```

Typical rows: research reports, marketing material, experiments, human docs, and media. Source code, build output, and dependency folders are not listed.

## Who edits what

| Area | Who edits | How |
|------|-----------|-----|
| `knowledge-base\` (its indexes included) | Coding agents, as part of their work | Fix a wrong or conflicting fact in the same change, without asking for approval first; the pull request review is the check. Bots only read it and report a wrong fact. |
| `design\` | Agents, with the user's approval | Notes through `agent-memory-notes-write`; summaries through `agent-memory-summary`; architecture fixes through `agent-memory-summary-drift`. |
| `bots\<group>\<bot>\` | That bot | The only place a bot may merge changes. |
| `bots\<group>\Shared\` and every `index.md` outside `knowledge-base\` | The owner, or an agent with the owner's approval | Bots may propose changes; the owner merges them. |
| `outside-memory-in-repo\index.md` | The owner, or an agent with approval | Update a row when a listed folder is added, renamed, or removed. |

A bot may merge changes only to its own folder. It proposes changes to `Shared\`, every index outside `knowledge-base\`, and `design\` for the owner to merge, and it never edits `knowledge-base\`.

## How memory is read and captured

- **Read** (`agent-memory-read` instruction): start at the main map; follow the rows whose When to read matches. For design, read `design\index.md`, always `design\global\`, then each area the task touches: its Memory notes (all rows, apply the matching ones), then the matching summaries, then the optional core docs. For facts, read `knowledge-base\index.md`, then the topic index, then only the matching files, and verify code-defined facts against the code.
- **Capture notes** (`agent-memory-notes-write` instruction): grade signals, ask before saving, then write the approved row to the owning area's `design\<area>\memory-notes.md` (org-wide notes to `design\global\memory-notes.md`). Creating a notes file also adds the area index's **Memory notes** section if missing.
- **Record summaries** (`agent-memory-summary` skill): write `Summary_<name>.md` into `design\<team>\`, `design\cross-team\`, or `design\global\`, and upsert its row in the **Design summaries** section of each owning area index.
- **Update facts**: when a change makes a knowledge-base fact wrong, or an agent finds a fact that conflicts with the code or the live behavior, the coding agent fixes the fact and its reason in the same change, without asking first; the pull request review is the check. These are fact updates, not notes. Bots report a wrong fact instead.
- **Scaffold or repair** (`agent-memory-init` skill): create this structure in a new repo, or audit an existing one and fix gaps with approval.

## Adding things

| To add | Create | Update only |
|--------|--------|-------------|
| A knowledge topic | `knowledge-base\<topic>\index.md` | `knowledge-base\index.md` |
| A sub-topic | `knowledge-base\<topic>\<sub>\index.md` | the topic's `index.md` |
| A design team | `design\<team>\index.md` and `memory-notes.md` | `design\index.md` |
| A bot group | `bots\<group>\index.md` | `bots\index.md` |
| A bot | `bots\<group>\<bot>\rules.md` | the group's `index.md` |
| An outside folder | nothing under `agent-memory\` | `outside-memory-in-repo\index.md` |
