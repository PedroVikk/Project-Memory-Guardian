---
description: Compare real code against persistent memory. Detect drift, anti-patterns, architectural violations.
---

# /audit-architecture

Audit the project. Never edits code — only reports.

## CHECKS

1. **Real code vs `ARCHITECTURE.md`** — layers / modules as documented? folder structure matches?
2. **Real code vs `STACK_RULES.md`** — only allowed deps? forbidden libs absent?
3. **Real code vs `LANGUAGE_RULES.md`** — naming conventions respected? no mixed-language identifiers?
4. **Real code vs active profile** — profile architecture rules followed? anti-patterns avoided?
5. **Anti-patterns** — god files (> threshold LOC), cyclic imports, duplicated business logic, direct DB access from presentation, logic in DTOs / entities.
6. **Boundary violations** — forbidden cross-layer imports, domain importing infrastructure, public APIs leaking internal types.
7. **Memory consistency** — `MODULES/` files referencing code that no longer exists; modules in code missing from `MODULES/`; stale ADRs not marked superseded.

## OUTPUT

Write `ai-memory/REPORTS/audit-<YYYY-MM-DD>.md`:

```
# AUDIT — <date>

## SUMMARY
<n> findings: <critical> / <major> / <minor>

## FINDINGS

### CRITICAL
- <path>: <issue> → <fix>

### MAJOR
- <path>: <issue> → <fix>

### MINOR
- <path>: <issue> → <fix>

## RECOMMENDED ACTIONS
1. <action>
```

Fixes happen via normal change flow + `/sync-memory`, not from this command.
