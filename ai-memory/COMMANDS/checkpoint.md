# /checkpoint

> Architectural snapshot at a milestone. Future sessions resume from here.

---

## PURPOSE

Freeze a point-in-time view of the project: state, risks, fragile spots, pending work.

---

## STEPS

1. Read `CURRENT_STATE.md`, `ARCHITECTURE.md`, latest `CHANGELOG.md` entries.
2. Identify the milestone slug (`bootstrap`, `mvp-auth`, `pre-release-1.2`, ...).
3. Compose checkpoint per `WRITING_STYLE.md` checkpoint format.
4. Write to `/ai-memory/CHECKPOINTS/<YYYY-MM-DD>-<slug>.md`.

---

## TEMPLATE

```
# CHECKPOINT — <YYYY-MM-DD> — <slug>

## SNAPSHOT
<one paragraph: where the project is>

## ARCHITECTURE STATE
<layers / modules / boundaries currently in force>

## MODULES TOUCHED SINCE LAST CHECKPOINT
- <module> — <change>

## OPEN RISKS
- <risk> → <mitigation or owner>

## FRAGILE MODULES
- <module> — <why fragile>

## PENDING TASKS
1. <task>

## NEXT SESSION SHOULD
1. <action>
```

---

## OUTPUT

```
Checkpoint written: CHECKPOINTS/<date>-<slug>.md
```

---

## FAILURE

- Empty `CURRENT_STATE.md` → run `/sync memory` first.
- Duplicate slug for same day → suffix `-2`, `-3`.
