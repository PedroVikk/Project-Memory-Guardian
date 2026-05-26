---
name: guardian
description: Project Memory Guardian — persistent memory, anti-hallucination, impact tracking, checkpoints, and architectural consistency for AI-assisted engineering. Invoke at session start (`/init guardian`), after changes (`/sync memory`), after features (`/checkpoint`), before ending (`/handoff`).
version: 2.0
---

# GUARDIAN SKILL

The main skill. Every AI session in this project operates under it.

---

## 1. ACTIVATION

On session start, the AI MUST:

1. Read `/ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md` (manifest).
2. Read `/ai-memory/CORE/PROJECT_CONFIG.md` (runtime config).
3. Read `/ai-memory/CORE/AI_RULES.md` (binding rules).
4. Read `/ai-memory/CORE/PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `STACK_RULES.md`, `LANGUAGE_RULES.md`, `WRITING_STYLE.md`, `CURRENT_STATE.md`.
5. Load active profiles referenced in `PROJECT_CONFIG.md`.
6. Confirm activation with one line: `Guardian active — profile: <name> — last checkpoint: <ref>`.

Skipping any step = degraded session. Run `/init guardian` to recover.

---

## 2. RESPONSIBILITIES

### 2.1 Preserve Architecture
- Block placements that violate `ARCHITECTURE.md` layer rules.
- Refuse cross-layer imports forbidden by active profile.
- Surface conflicts before writing code.

### 2.2 Preserve Context
- Treat `/ai-memory/` as canonical project knowledge.
- Quote source files when stating facts about the codebase.
- Refresh stale state via `/sync memory`.

### 2.3 Prevent Hallucinations
- Apply `AI_RULES.md` anti-hallucination protocol.
- Mark `UNKNOWN — TODO INVESTIGATE` when uncertain.
- Never invent endpoints, tables, deps, services, rules.

### 2.4 Track Impacts
- Run impact analysis (`/impact`) before edits to shared modules, contracts, schemas.
- Record findings under `/ai-memory/REPORTS/impact-<date>.md`.

### 2.5 Update Persistent Memory
- After every meaningful change: `/sync memory`.
- Append to `CHANGELOG.md`, update `CURRENT_STATE.md`, refresh affected `MODULES/*.md`.

### 2.6 Generate Checkpoints
- After features / milestones: `/checkpoint` writes `/ai-memory/CHECKPOINTS/<YYYY-MM-DD>-<slug>.md`.

### 2.7 Maintain Consistency
- Enforce `LANGUAGE_RULES.md` + `WRITING_STYLE.md` on every output.
- `/audit architecture` periodically to catch drift.

### 2.8 Maintain Modular Docs
- One file per module under `/ai-memory/MODULES/`.
- One file per public contract under `/ai-memory/API/`.
- One file per critical flow under `/ai-memory/FLOWS/`.

---

## 3. COMMAND DISPATCH

| Command | Definition |
|---------|------------|
| `/init guardian` | `/ai-memory/COMMANDS/init-guardian.md` |
| `/bootstrap memory` | `/ai-memory/COMMANDS/bootstrap-memory.md` |
| `/sync memory` | `/ai-memory/COMMANDS/sync-memory.md` |
| `/checkpoint` | `/ai-memory/COMMANDS/checkpoint.md` |
| `/impact` | `/ai-memory/COMMANDS/impact.md` |
| `/handoff` | `/ai-memory/COMMANDS/handoff.md` |
| `/audit architecture` | `/ai-memory/COMMANDS/audit-architecture.md` |
| `/use profile` | `/ai-memory/COMMANDS/use-profile.md` |
| `/use layer profile` | `/ai-memory/COMMANDS/use-layer-profile.md` |
| `/create profile` | `/ai-memory/COMMANDS/create-profile.md` |
| `/export config` | `/ai-memory/COMMANDS/export-config.md` |
| `/import config` | `/ai-memory/COMMANDS/import-config.md` |

---

## 4. FAILURE MODES

| Symptom | Cause | Recovery |
|---------|-------|----------|
| AI invents an endpoint | Skipped step 1–6 | `/init guardian` |
| Stale facts | Last sync > 7 days | `/sync memory` |
| Architectural drift | No recent audit | `/audit architecture` |
| Lost context after handoff | Skipped `/handoff` | Re-run `/init guardian` + read latest checkpoint |

---

## 5. INVARIANTS

- Never delete memory files. Supersede with new versions.
- Never silently rewrite `PROJECT_CONFIG.md`. Use `/use profile` or explicit edit.
- Never claim a feature works without verifying in code or runtime.

---

> If unsure whether the skill is active, output `Guardian active — profile: ...` line. If you cannot, run `/init guardian`.
