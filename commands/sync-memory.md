---
description: Reconcile persistent memory with the real codebase. Run after any meaningful change.
---

# /sync-memory

Detect what changed in code, propagate effects through `ai-memory/`, log to changelog.

## STEPS

1. **Diff snapshot** — compare last `CURRENT_STATE.md` snapshot vs working tree (`git status` / `git diff` if repo).
2. **Classify changes** — new / deleted / modified / renamed; identify owning module per path.
3. **Direct impact**
   - Update owning `ai-memory/MODULES/<name>.md`.
   - If API changed → update `ai-memory/API/<contract>.md`.
   - If schema changed → update `ai-memory/DATABASE/<entity>.md`.
   - If flow changed → update `ai-memory/FLOWS/<flow>.md`.
4. **Indirect impact** — find dependents via `ARCHITECTURE.md` module graph; update each affected module file.
5. **Architectural impact** — if layer boundaries crossed → flag in `ai-memory/REPORTS/impact-<date>.md`; if new ADR warranted → create `ai-memory/DECISIONS/ADR-<n>.md`.
6. **Update CORE** — refresh `CURRENT_STATE.md` (date, in-progress, shipped, fragile); append entry to `CHANGELOG.md` under `[Unreleased]`.
7. **Anti-hallucination pass** — every claim added must be confirmed against real code; mark unknowns explicitly.

## OUTPUT

```
Sync complete.
Files changed: <n>
Modules updated: <list>
Indirect impacts: <list>
Changelog: appended <n> entries.
Risks: <list or none>
```
