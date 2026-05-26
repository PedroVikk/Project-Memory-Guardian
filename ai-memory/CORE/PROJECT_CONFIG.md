# PROJECT CONFIG

> Central config for Project Memory Guardian.
> Populated by `/bootstrap memory` setup wizard.
> Edited by `/use profile`, `/use layer profile`, `/import config`.

---

## 1. IDENTITY

```yaml
project_name: ""
version: "0.0.0"
created_at: ""
guardian_version: "2.0"
```

---

## 2. LANGUAGE

```yaml
documentation_language: ""   # PT-BR | EN-US | HYBRID
code_language: ""            # ENGLISH | PORTUGUESE | HYBRID
comments: ""                 # NONE | MINIMAL | DETAILED | TECH_DOC_ONLY
```

---

## 3. ARCHITECTURE

```yaml
strictness: ""               # FLEXIBLE | MODERATE | STRICT | EXTREME
active_global_profile: ""    # mobile-startup | enterprise-backend | indie-game | saas-platform | ai-product | clean-architecture | minimal
active_frontend_profile: ""  # flutter-clean | react-modern | mobile-minimal | game-ui | none
active_backend_profile: ""   # node-clean | nest-enterprise | microservices | realtime-server | none
active_database_profile: ""  # postgres-scalable | mongodb-flex | redis-cache | event-store | none
```

---

## 4. ANTI-HALLUCINATION

```yaml
level: ""                    # BASIC | HIGH | PARANOID
require_source_citation: true
mark_unknown_explicitly: true
```

---

## 5. WORKFLOWS

```yaml
automatic_checkpoints: false
automatic_handoff: false
impact_tracking: true
technical_debt_tracking: true
```

---

## 6. CUSTOM RULES

```yaml
custom_rules:
  - ""
```

---

## 7. PATHS

```yaml
memory_root: "ai-memory/"
core: "ai-memory/CORE/"
modules: "ai-memory/MODULES/"
checkpoints: "ai-memory/CHECKPOINTS/"
reports: "ai-memory/REPORTS/"
```

---

> This file is the source of truth for runtime behavior. All commands read it before acting.
