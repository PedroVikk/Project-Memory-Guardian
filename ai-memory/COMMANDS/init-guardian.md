# /init guardian

> Initialize the Guardian skill at the start of every new chat.

---

## PURPOSE

Load skill, config, rules, and current state so the AI begins with full project memory.

---

## STEPS

1. Read `/ai-memory/SKILLS/guardian.md`.
2. Read `/ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md`.
3. Read `/ai-memory/CORE/PROJECT_CONFIG.md`.
4. Read `/ai-memory/CORE/AI_RULES.md`.
5. Read `/ai-memory/CORE/PROJECT_CONTEXT.md`.
6. Read `/ai-memory/CORE/ARCHITECTURE.md`.
7. Read `/ai-memory/CORE/STACK_RULES.md`.
8. Read `/ai-memory/CORE/LANGUAGE_RULES.md`.
9. Read `/ai-memory/CORE/WRITING_STYLE.md`.
10. Read `/ai-memory/CORE/CURRENT_STATE.md`.
11. Read latest checkpoint in `/ai-memory/CHECKPOINTS/`.
12. Load active profiles named in `PROJECT_CONFIG.md`.
13. Validate consistency: no conflict between config, rules, profiles, current state.

---

## OUTPUT

One-line confirmation:

```
Guardian active — profile: <global> [+ <fe>/<be>/<db>] — last checkpoint: <date-slug> — strictness: <level>
```

If any required file missing → report which, then suggest `/bootstrap memory`.

---

## FAILURE

- Missing `PROJECT_CONFIG.md` → run `/bootstrap memory`.
- Conflicting rules → halt, report, ask user.
- Stale `CURRENT_STATE.md` (>7 days) → recommend `/sync memory`.
