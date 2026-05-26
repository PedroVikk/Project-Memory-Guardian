---
description: Author a new project profile (global or layer-specific).
argument-hint: <global|frontend|backend|database> <name>
---

# /create-profile

Create a new profile.

- `<scope>` ∈ `global | frontend | backend | database`
- `<name>` — kebab-case slug

## STEPS

1. Resolve target path:
   - `global` → `ai-memory/PROFILES/<name>.md`
   - layer → `ai-memory/PROFILES/<LAYER>/<name>.md`
2. If file already exists → refuse, suggest version suffix.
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

## TEMPLATE — GLOBAL

```
# PROFILE — <name>

## ARCHITECTURE
<style + layer rules>

## ANTI-HALLUCINATION
<BASIC | HIGH | PARANOID>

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

## TEMPLATE — LAYER

Mirror the structure of existing layer profiles (`ai-memory/PROFILES/<LAYER>/*.md`).

## OUTPUT

```
Profile created: <path>
Apply with: /use-profile <name>   (or /use-layer-profile <layer> <name>)
```
