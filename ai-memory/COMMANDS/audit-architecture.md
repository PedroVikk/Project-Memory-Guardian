# /audit architecture

> Compare real code against persistent memory. Catch drift.

---

## PURPOSE

Detect inconsistencies, anti-patterns, duplicated logic, architectural violations.

---

## CHECKS

### 1. Real code vs `ARCHITECTURE.md`
- Layers as documented? Modules as listed?
- Folder structure matches?

### 2. Real code vs `STACK_RULES.md`
- Only allowed deps in `package.json` / equivalent?
- Forbidden libs absent?

### 3. Real code vs `LANGUAGE_RULES.md`
- Naming conventions respected?
- No mixed-language identifiers?

### 4. Real code vs active profile
- Profile architecture rules followed?
- Profile anti-patterns avoided?

### 5. Anti-patterns
- God classes / files (> N LOC threshold).
- Cyclic imports.
- Duplicated business logic.
- Direct DB access from presentation layer.
- Logic in DTOs / entities outside spec.

### 6. Boundary violations
- Forbidden cross-layer imports.
- Domain importing infrastructure.
- Public APIs leaking internal types.

### 7. Memory consistency
- Modules in `MODULES/` that no longer exist in code.
- Modules in code missing from `MODULES/`.
- Stale ADRs not marked superseded.

---

## OUTPUT

Write `/ai-memory/REPORTS/audit-<YYYY-MM-DD>.md`:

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

---

## INVARIANT

Audit never edits code. It reports. Fixes happen via normal change flow + `/sync memory`.
