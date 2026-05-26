---
description: Architectural snapshot at a milestone. Future sessions resume from here.
argument-hint: [slug]
---

# /checkpoint

Freeze a point-in-time view of the project: state, risks, fragile spots, pending work.

Optional argument: milestone slug (e.g. `bootstrap`, `mvp-auth`, `pre-release-1.2`). If omitted, ask user.

## STEPS

1. Read `ai-memory/CORE/CURRENT_STATE.md`, `ARCHITECTURE.md`, latest `CHANGELOG.md` entries.
2. Compose checkpoint per template below.
3. Write to `ai-memory/CHECKPOINTS/<YYYY-MM-DD>-<slug>.md`.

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

## OUTPUT

```
Checkpoint written: ai-memory/CHECKPOINTS/<date>-<slug>.md
```

## FAILURE

- Empty `CURRENT_STATE.md` → run `/sync-memory` first.
- Duplicate slug for same day → suffix `-2`, `-3`.
