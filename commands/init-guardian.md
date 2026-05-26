---
description: Initialize Project Memory Guardian for this chat — load skill, config, rules, current state.
---

# /init-guardian

You are running the Project Memory Guardian initialization ritual. Execute every step:

1. Read `ai-memory/SKILLS/guardian.md`. If missing, tell user `ai-memory/` not found → run `/bootstrap-memory`.
2. Read `ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md` (manifest).
3. Read `ai-memory/CORE/PROJECT_CONFIG.md` (runtime config).
4. Read `ai-memory/CORE/AI_RULES.md` (binding rules).
5. Read `ai-memory/CORE/PROJECT_CONTEXT.md`.
6. Read `ai-memory/CORE/ARCHITECTURE.md`.
7. Read `ai-memory/CORE/STACK_RULES.md`.
8. Read `ai-memory/CORE/LANGUAGE_RULES.md`.
9. Read `ai-memory/CORE/WRITING_STYLE.md`.
10. Read `ai-memory/CORE/CURRENT_STATE.md`.
11. Read the latest file in `ai-memory/CHECKPOINTS/` (if any).
12. Load active profiles named in `PROJECT_CONFIG.md`:
    - `active_global_profile` → `ai-memory/PROFILES/<name>.md`
    - `active_frontend_profile` → `ai-memory/PROFILES/FRONTEND/<name>.md`
    - `active_backend_profile`  → `ai-memory/PROFILES/BACKEND/<name>.md`
    - `active_database_profile` → `ai-memory/PROFILES/DATABASE/<name>.md`
13. Validate consistency: no conflict between config, rules, profiles, current state.

## OUTPUT

One-line confirmation:

```
Guardian active — profile: <global> [+ <fe>/<be>/<db>] — last checkpoint: <date-slug> — strictness: <level>
```

If `PROJECT_CONFIG.md` empty/unset → report DEGRADED state, suggest `/bootstrap-memory`.
If `CURRENT_STATE.md` last update > 7 days → recommend `/sync-memory`.
