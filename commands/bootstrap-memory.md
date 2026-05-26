---
description: Setup wizard — install ai-memory/ structure, interview user, analyze repo, generate first checkpoint.
---

# /bootstrap-memory

One-time setup. Run once per project.

## PHASE 0 — INSTALL STRUCTURE

If `ai-memory/` does not exist in current working directory:
- Create folder tree:
  ```
  ai-memory/
    CORE/  MODULES/  API/  DATABASE/  FLOWS/  DECISIONS/
    CHECKPOINTS/  REPORTS/  COMMANDS/  SKILLS/
    PROFILES/{,FRONTEND/,BACKEND/,DATABASE/}
  ```
- Copy template files from `${CLAUDE_PLUGIN_ROOT}/ai-memory/` into the new `ai-memory/`. (If `CLAUDE_PLUGIN_ROOT` env var not set, copy from this plugin's own `ai-memory/` folder — `Read` the files and `Write` them at the destination.)

## PHASE 1 — INTERVIEW (10 questions)

Ask one at a time. Save answers to `ai-memory/CORE/PROJECT_CONFIG.md`.

### Q1 — Documentation Language
```
[ ] Portuguese (PT-BR)
[ ] English (EN-US)
[ ] Hybrid
```

### Q2 — Code Language
```
[ ] English
[ ] Portuguese
[ ] Hybrid
```

### Q3 — Comments
```
[ ] No comments
[ ] Minimal comments
[ ] Detailed comments
[ ] Technical documentation only
```

### Q4 — Architectural Strictness
```
[ ] Flexible
[ ] Moderate
[ ] Strict
[ ] Extremely strict
```

### Q5 — Anti-Hallucination Level
```
[ ] Basic
[ ] High
[ ] Paranoid
```

### Q6 — Automatic Checkpoints
```
[ ] Yes
[ ] No
```

### Q7 — Automatic Handoff
```
[ ] Yes
[ ] No
```

### Q8 — Impact Tracking
```
[ ] Yes
[ ] No
```

### Q9 — Technical Debt Tracking
```
[ ] Yes
[ ] No
```

### Q10 — Custom Rules
```
Free-form: any custom rules / behaviors for the AI.
```

## PHASE 2 — PROFILE SELECTION

Offer choices from `ai-memory/PROFILES/`:
- Global profile (required).
- Frontend / Backend / Database profiles (optional).

Save selections into `PROJECT_CONFIG.md`.

## PHASE 3 — PROJECT ANALYSIS

1. Detect stack: read `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.
2. Map top-level folders → fill `ARCHITECTURE.md` layer table.
3. Identify modules → one file per module under `ai-memory/MODULES/`.
4. Identify public contracts (HTTP, gRPC, CLI, events) → `ai-memory/API/`.
5. Identify schemas / migrations → `ai-memory/DATABASE/`.
6. Identify critical flows (auth, checkout, ingest, ...) → `ai-memory/FLOWS/`.

Whatever cannot be confirmed → mark `UNKNOWN — TODO INVESTIGATE`. Never invent.

## PHASE 4 — SEED CORE FILES

Populate from analysis: `PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `STACK_RULES.md`, `CURRENT_STATE.md`.

## PHASE 5 — FIRST CHECKPOINT

Run `/checkpoint` with slug `bootstrap`.

## OUTPUT

```
Bootstrap complete.
Profile: <global> [+ layer profiles]
Modules detected: <n>
Checkpoint: ai-memory/CHECKPOINTS/<date>-bootstrap.md
Next: /init-guardian at every new chat.
```
