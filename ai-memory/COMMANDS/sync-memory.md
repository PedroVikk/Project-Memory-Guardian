# /sync memory

> Reconcile persistent memory with the real codebase. Run after any meaningful change.

---

## PURPOSE

Detect what changed in code, propagate effects through memory, log to changelog.

---

## STEPS

1. **Diff snapshot**
   - Compare last `CURRENT_STATE.md` snapshot vs working tree (use `git status` / `git diff` if repo).
2. **Classify changes**
   - new file / deleted / modified / renamed.
   - which module owns each path.
3. **Direct impact**
   - update the owning `MODULES/<name>.md`.
   - if API changed → update `API/<contract>.md`.
   - if schema changed → update `DATABASE/<entity>.md`.
   - if flow changed → update `FLOWS/<flow>.md`.
4. **Indirect impact**
   - find dependents via `ARCHITECTURE.md` module graph.
   - update each affected module file.
5. **Architectural impact**
   - if layer boundaries crossed → flag in `REPORTS/impact-<date>.md`.
   - if new ADR warranted → create `DECISIONS/ADR-<n>.md`.
6. **Update CORE**
   - refresh `CURRENT_STATE.md` (date, in-progress, shipped, fragile).
   - append entry to `CHANGELOG.md` under `[Unreleased]`.
7. **Anti-hallucination pass**
   - for every claim added, confirm against real code.
   - mark unknowns explicitly.

---

## OUTPUT

```
Sync complete.
Files changed: <n>
Modules updated: <list>
Indirect impacts: <list>
Changelog: appended <n> entries.
Risks: <list or none>
```

---

## FAILURE

- No git history → run analysis against last checkpoint snapshot.
- Conflicting memory vs code → trust code, supersede memory, note in `REPORTS/`.
