---
applyTo: "**"
---

# Read the agent memory before you plan or change code

`agent-memory\` holds what the code can't tell you. Code, tests, and config stay authoritative for what the system does and how.

1. Start at `agent-memory\index.md` and open only the rows whose **When to read** matches your task. Every index below it works the same way.
2. **Design memory** (`design\`): read `design\global\` and each matching area. In an area, read all of `memory-notes.md` and apply the matching rows, then open only the matching `Summary_*.md` (including `design\cross-team\`). Verify implementation details in the code.
3. **Knowledge base** (`knowledge-base\`): read it before production work (investigations, deployments, configuration changes) and whenever the task depends on current facts; open only the matching topic files. For anything the code defines, follow the link and trust the code. Report a conflict; never edit it without the owner's approval.
4. **Bots** and **outside memory in repo**: open them only when the task involves the bots or those folders. Read `human-docs\` only when the user asks.
5. Name the memory entries that informed your plan.

If `agent-memory\` has no `index.md`, read what exists and suggest the `agent-memory-init` skill.