---
applyTo: "**"
---

# Capture durable notes in the design memory

A note keeps a single decision and its **why** that a future agent can't recover from the repository, scoped by **When to read**.

- **Gate.** Propose a note only if the user stated or confirmed it, it will matter for future work, and code, tests, config, or docs don't already show it: a decision with its reason, a rejected alternative, a constraint or non-goal, external context, or a preference. Never infer a reason. Never store architecture, behavior, file locations, commands, secrets, or transient status.
- **When.** Check each user message, and again before you finish or open a PR. Propose on one HIGH signal (an explicit decision, constraint, or rejected alternative with its reason) or two MED signals (confirmed preferences or external context). Otherwise stay silent.
- **Ask first.** Never save silently. Show the row (Date | Note: one sentence with its "because" | When to read: the task or area plus anchors | Confidence) and ask the user to approve, edit, or skip. Then ask where:
  - **Team memory**: the owning area's `agent-memory\design\<area>\memory-notes.md`, or `design\global\memory-notes.md` for an org-wide note. Upsert instead of duplicating, and leave it uncommitted so it ships with the PR.
  - **Personal Copilot memory**: for the user's cross-repo preferences.
- **Not notes.** A broad current fact and its reason go straight into `agent-memory\knowledge-base\` in the same change, without asking for approval first; the pull request review is the check. That includes fixing a fact your change makes wrong, or one you find conflicts with the code or the live behavior. Keep the topic index current. One feature's design and decisions go into a design summary through the `agent-memory-summary` skill. A broad, recurring rule belongs in the area's `systemPatterns.md`.