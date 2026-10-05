# decision-log

> A Claude Code skill that automatically logs every non-obvious architectural decision with its reasoning.

![Claude Code](https://img.shields.io/badge/Claude_Code-skill-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## The Problem

Why was this approach chosen? Why this library? Why this schema?

Nobody knows six months later. Decisions made in a Claude session leave no trace. The reasoning disappears. The same choices get argued over again, or silently reversed.

---

## Before / After

**Without decision-log**
```
[6 months later]
Dev: Why are we using Zustand instead of Redux?
Team: ...no idea, it was already like this
Dev: Why is this schema denormalized?
Team: we think it was a performance thing?
```

**With decision-log**
```
DECISIONS.md:

## State management: Zustand over Redux
Date: 2026-01-15
Decision: Use Zustand for client state management.
Why: Redux adds significant boilerplate for a project this size.
Alternatives considered: Redux Toolkit (too heavy), Context API (no devtools).
Files affected: src/store/
```

---

## Install

**Personal install** (available in every project):

```bash
mkdir -p ~/.claude/skills/decision-log
curl -fsSL -o ~/.claude/skills/decision-log/SKILL.md \
  https://raw.githubusercontent.com/Feli2arias/decision-log/main/SKILL.md
```

**Project install** (shared with your team via the repo): run the same commands from the project root, replacing `~/.claude/skills` with `.claude/skills`.

Start a new Claude Code session so the skill is picked up. Claude loads it automatically when the task matches its description, or you can invoke it manually with `/decision-log`.

---

## What It Enforces

| Rule | Why |
|------|-----|
| Log every non-trivial decision to DECISIONS.md | Persistent record survives sessions |
| Format: decision, why, alternatives considered | Full context, not just the outcome |
| Log immediately — not at session end | Reasoning is freshest right after deciding |
| Append only — never edit past entries | Preserves history honestly |
| Link to affected files | Traceability |

---

## What It Doesn't Change

Implementation quality and decision-making rigor are never compromised.

---

## License

MIT
