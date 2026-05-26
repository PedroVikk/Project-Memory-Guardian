---
description: Apply a layer-specific profile (frontend / backend / database).
argument-hint: <layer> <profile-name>
---

# /use-layer-profile

Apply a layer-scoped profile.

- `<layer>` ∈ `frontend | backend | database`
- `<profile-name>` from `ai-memory/PROFILES/<LAYER>/`

Available:
- frontend: `flutter-clean`, `react-modern`, `mobile-minimal`, `game-ui`
- backend: `node-clean`, `nest-enterprise`, `microservices`, `realtime-server`
- database: `postgres-scalable`, `mongodb-flex`, `redis-cache`, `event-store`

## STEPS

1. Validate `ai-memory/PROFILES/<LAYER>/<name>.md` exists. If not, list available and abort.
2. Read the profile.
3. Apply layer-scoped rules:
   - frontend: UI architecture, componentization, state mgmt, folder structure, anti-patterns.
   - backend: API architecture, services, repositories, security, DTO rules, events, observability.
   - database: modeling, migrations, indexing, naming, scalability, forbidden patterns.
4. Update `PROJECT_CONFIG.md` → `active_<layer>_profile: <name>`.
5. Run `/audit-architecture` scoped to the layer.

## OUTPUT

```
<Layer> profile applied: <name>
Layer-scoped violations: <n>
```

## INVARIANT

Layer profiles compose with global profile. On conflict: global wins unless layer is strictly tighter.
