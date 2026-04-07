---
name: decision-log
description: Use when making architectural choices, selecting dependencies, designing data models, or any decision where the reasoning should be preserved for future reference.
---

# Decision Log

**Core rule:** every non-obvious decision gets logged with its reasoning.

---

## When to Log

Log when:
- Choosing between two or more valid approaches
- Selecting a library or dependency
- Designing a data model or schema
- Deciding on an API contract
- Choosing a file structure or naming convention
- Making a performance trade-off

Don't log:
- Obvious implementation details
- Standard language idioms
- Decisions explicitly dictated by the user

## The Format

Append to `DECISIONS.md` in the project root:

```
## [Short title of decision]
**Date:** YYYY-MM-DD
**Decision:** What was decided, in one sentence.
**Why:** The reasoning — what problem this solves, what was considered.
**Alternatives considered:** What else was evaluated and why it was rejected.
**Files affected:** Relevant paths.
```

## Rules

- Log immediately after making the decision — not at end of session
- Keep entries short — the format above, nothing more
- Append only — never edit or remove past entries
- If DECISIONS.md doesn't exist, create it

---

## What Stays the Same

Implementation quality and decision-making rigor are never compromised.

---

## Manual Activation

Invoke with `/decision-log` at the start of any architectural or design session.
