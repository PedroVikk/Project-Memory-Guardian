---
description: End-of-chat ritual. Generate resumption packet so next session loses no context.
argument-hint: [slug]
---

# /handoff

Produce a resumption packet so the next session (any AI, any human) loses no context.

## STEPS

1. Read `ai-memory/CORE/CURRENT_STATE.md`, recent `CHANGELOG.md` entries, this session's modifications.
2. Identify decisions made this session — record under `ai-memory/DECISIONS/` if architectural.
3. Identify open threads (unfinished work, unresolved questions).
4. Generate handoff at `ai-memory/REPORTS/handoff-<YYYY-MM-DD>-<slug>.md`.
5. If `automatic_checkpoints: true` in `PROJECT_CONFIG.md` → also run `/checkpoint`.

## TEMPLATE

```
# HANDOFF — <YYYY-MM-DD> — <slug>

## SESSION SUMMARY
<what was done in this chat>

## ARCHITECTURE STATE
<any changes since last checkpoint>

## ONGOING WORK
- <item> — <% complete> — <next step>

## DECISIONS MADE
- <decision> → <ADR ref if any>

## OPEN QUESTIONS
- <question> — <who can answer>

## RISKS
- <risk> — <mitigation>

## NEXT SESSION SHOULD
1. Run `/init-guardian`.
2. Read this handoff.
3. <action>
```

## OUTPUT

```
Handoff written: ai-memory/REPORTS/handoff-<date>-<slug>.md
Next session: /init-guardian → read handoff → resume.
```
