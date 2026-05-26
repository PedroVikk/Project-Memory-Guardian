# /use profile

> Apply a global project profile.

---

## INPUT

```
/use profile <profile-name>
```

`<profile-name>` ∈ `/ai-memory/PROFILES/*.md` (without `.md`).

---

## STEPS

1. Validate profile exists at `/ai-memory/PROFILES/<name>.md`.
2. Read profile file.
3. Apply:
   - workflow rules
   - architecture rules
   - documentation rules
   - anti-hallucination level
   - engineering priorities
4. Update `PROJECT_CONFIG.md` → `active_global_profile`.
5. If profile tightens strictness or anti-hallucination → propagate to config.
6. Run `/audit architecture` to detect immediate violations.

---

## OUTPUT

```
Profile applied: <name>
Strictness: <level>
Anti-hallucination: <level>
Immediate violations: <n> (see REPORTS/audit-<date>.md)
```

---

## INVARIANT

A profile NEVER loosens `AI_RULES.md` invariants. It can only tighten them.
