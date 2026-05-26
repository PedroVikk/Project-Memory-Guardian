# ARCHITECTURE

> The shape of the system. Layers, modules, boundaries, data flow.
> Source of truth for `/audit architecture` and `/impact`.

---

## 1. HIGH-LEVEL DIAGRAM

```
[ Client ] → [ API Gateway ] → [ Services ] → [ Data Layer ]
                                    │
                                    └─→ [ Events / Queues ]
```

_(Replace with real diagram once project is mapped.)_

---

## 2. LAYERS

| Layer | Responsibility | Tech |
|-------|----------------|------|
| Presentation | UI / API surface | |
| Application | Use cases / orchestration | |
| Domain | Business rules / entities | |
| Infrastructure | DB, queues, external APIs | |

---

## 3. MODULES

> Each module gets its own file under `/ai-memory/MODULES/<name>.md`.

| Module | Owns | Depends on |
|--------|------|------------|
| | | |

---

## 4. BOUNDARIES

- **Public contracts:** _(API endpoints, events, CLI)_
- **Internal-only:** _(modules forbidden from cross-talking)_
- **Forbidden imports:** _(layer X must NOT import from layer Y)_

---

## 5. DATA FLOW

1. _(Trace a typical request end-to-end)_

---

## 6. CROSS-CUTTING CONCERNS

- **Auth:** _(strategy, where enforced)_
- **Logging:** _(framework, format)_
- **Errors:** _(propagation rules)_
- **Config:** _(env vars, secrets)_

---

## 7. ARCHITECTURAL DECISIONS

> Record each big call under `/ai-memory/DECISIONS/ADR-<n>.md`.

| ADR | Title | Status |
|-----|-------|--------|
| | | |

---

> Anti-hallucination: if a box is empty, write `UNKNOWN`. Do NOT invent layers, modules, or flows.
