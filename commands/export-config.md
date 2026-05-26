---
description: Export full Guardian configuration to a single portable YAML.
---

# /export-config

Bundle current Guardian setup for sharing / versioning / reuse.

## STEPS

1. Read `ai-memory/CORE/PROJECT_CONFIG.md`.
2. Read active profiles referenced in config.
3. Read `LANGUAGE_RULES.md`, `WRITING_STYLE.md`, `AI_RULES.md` (custom overrides only).
4. Bundle into a single YAML document.
5. Write to `ai-memory/REPORTS/config-export-<YYYY-MM-DD>.yaml`.

## OUTPUT STRUCTURE

```yaml
guardian_version: "2.0"
exported_at: "<ISO timestamp>"
project_name: "<name>"

config:
  # full PROJECT_CONFIG.md contents

profiles:
  global:   { name: "...", body: "..." }
  frontend: { name: "...", body: "..." }
  backend:  { name: "...", body: "..." }
  database: { name: "...", body: "..." }

overrides:
  language_rules: "..."
  writing_style:  "..."
  ai_rules:       "..."
```

## OUTPUT

```
Exported: ai-memory/REPORTS/config-export-<date>.yaml
Import elsewhere with: /import-config <path>
```
