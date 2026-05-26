# /create profile

> Create a new project profile (global or layer).

---

## INPUT

```
/create profile <scope> <name>
```

- `<scope>` ∈ `global | frontend | backend | database`
- `<name>` — kebab-case slug

---

## STEPS

1. Resolve target path:
   - `global` → `/ai-memory/PROFILES/<name>.md`
   - layer → `/ai-memory/PROFILES/<LAYER>/<name>.md`
2. Refuse if file already exists (suggest version suffix).
3. Interview user for:
   - architecture style
   - anti-hallucination level
   - conventions
   - workflow
   - priorities
   - documentation style
   - engineering rules
   - (layer profiles) layer-specific fields
4. Write profile per template below.

---

## TEMPLATE — GLOBAL

```
# PROFILE — <name>

## ARCHITECTURE
<style + layer rules>

## ANTI-HALLUCINATION
<basic | high | paranoid>

## CONVENTIONS
- <rule>

## WORKFLOW
1. <step>

## PRIORITIES
1. <priority>

## DOCUMENTATION STYLE
<rules>

## ENGINEERING RULES
- <rule>

## ANTI-PATTERNS
- <pattern> → <why forbidden>
```

---

## TEMPLATE — LAYER

Use the corresponding layer template under `/ai-memory/PROFILES/<LAYER>/`.

---

## OUTPUT

```
Profile created: <path>
Apply with: /use profile <name>  (or /use layer profile <layer> <name>)
```
