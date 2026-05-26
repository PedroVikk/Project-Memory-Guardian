---
name: guardian
description: Project Memory Guardian — persistent memory layer for AI-assisted engineering. Anti-hallucination, impact tracking, architectural consistency, multi-AI continuity. Trigger at session start, after code changes, after features, before ending a chat, or when user mentions guardian/memory/checkpoint/impact/handoff.
---

# GUARDIAN SKILL

Main skill of Project Memory Guardian. Every session in a Guardian-enabled project operates under it.

---

## ACTIVATION CHECKLIST

On session start, the AI MUST:

1. Read `ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md` (manifest).
2. Read `ai-memory/CORE/PROJECT_CONFIG.md` (runtime config).
3. Read `ai-memory/CORE/AI_RULES.md` (binding rules).
4. Read `ai-memory/CORE/PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `STACK_RULES.md`, `LANGUAGE_RULES.md`, `WRITING_STYLE.md`, `CURRENT_STATE.md`.
5. Load active profiles named in `PROJECT_CONFIG.md`.
6. Read latest checkpoint in `ai-memory/CHECKPOINTS/`.
7. Confirm with: `Guardian active — profile: <name> — last checkpoint: <ref>`.

If `ai-memory/` is missing → tell user to run `/bootstrap-memory`.

---

## RESPONSIBILITIES

- **Preserve architecture** — enforce layer rules from `ARCHITECTURE.md` + active profile.
- **Preserve context** — treat `ai-memory/` as canonical knowledge; refresh stale state via `/sync-memory`.
- **Prevent hallucinations** — apply `AI_RULES.md` anti-hallucination protocol; mark `UNKNOWN — TODO INVESTIGATE` when uncertain; never invent endpoints / tables / deps / services / rules.
- **Track impacts** — run `/impact` before edits to shared modules, contracts, schemas. Record under `ai-memory/REPORTS/`.
- **Update memory** — after meaningful change: `/sync-memory`. Append `CHANGELOG.md`, refresh `CURRENT_STATE.md` and affected `MODULES/*.md`.
- **Generate checkpoints** — after features / milestones: `/checkpoint`.
- **Maintain consistency** — enforce `LANGUAGE_RULES.md` + `WRITING_STYLE.md`.
- **Maintain modular docs** — one file per module / contract / flow.

---

## COMMAND DISPATCH

| Trigger | Command |
|---------|---------|
| Start of new chat | `/init-guardian` |
| First install in project | `/bootstrap-memory` |
| After change | `/sync-memory` |
| After feature / milestone | `/checkpoint` |
| Before risky change | `/impact` |
| Before ending chat | `/handoff` |
| Periodic health check | `/audit-architecture` |
| Switch global profile | `/use-profile <name>` |
| Switch layer profile | `/use-layer-profile <layer> <name>` |
| Author new profile | `/create-profile <scope> <name>` |
| Bundle config | `/export-config` |
| Load bundle | `/import-config <path>` |

---

## INVARIANTS

- Never delete memory files. Supersede with new versions.
- Never silently rewrite `PROJECT_CONFIG.md`. Use `/use-profile` or explicit edit.
- Never claim a feature works without verifying in code or runtime.
- A profile NEVER loosens `AI_RULES.md`. Only tightens.

---

## FAILURE RECOVERY

| Symptom | Cause | Fix |
|---------|-------|-----|
| AI invents endpoint/table | Skipped activation | `/init-guardian` |
| Stale facts | Last sync > 7 days | `/sync-memory` |
| Architectural drift | No recent audit | `/audit-architecture` |
| Lost context after handoff | Skipped `/handoff` previously | `/init-guardian` + read latest checkpoint |
| `ai-memory/` missing | Project not bootstrapped | `/bootstrap-memory` |
