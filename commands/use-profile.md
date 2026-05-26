---
description: Apply a global project profile.
argument-hint: <profile-name>
---

# /use-profile

Apply a global profile from `ai-memory/PROFILES/`.

Available: `mobile-startup`, `enterprise-backend`, `indie-game`, `saas-platform`, `ai-product`, `clean-architecture`, `minimal`, or any custom profile.

## STEPS

1. Validate `ai-memory/PROFILES/<name>.md` exists. If not, list available and abort.
2. Read the profile file.
3. Apply: workflow rules, architecture rules, documentation rules, anti-hallucination level, engineering priorities.
4. Update `ai-memory/CORE/PROJECT_CONFIG.md` → `active_global_profile: <name>`.
5. If profile tightens strictness or anti-hallucination → propagate to config.
6. Run `/audit-architecture` to detect immediate violations.

## OUTPUT

```
Profile applied: <name>
Strictness: <level>
Anti-hallucination: <level>
Immediate violations: <n> (see ai-memory/REPORTS/audit-<date>.md)
```

## INVARIANT

A profile NEVER loosens `AI_RULES.md` invariants. Only tightens.
