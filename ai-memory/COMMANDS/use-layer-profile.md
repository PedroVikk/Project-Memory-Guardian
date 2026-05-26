# /use layer profile

> Apply a layer-specific profile (frontend / backend / database).

---

## INPUT

```
/use layer profile <layer> <profile-name>
```

- `<layer>` ∈ `frontend | backend | database`
- `<profile-name>` ∈ `/ai-memory/PROFILES/<LAYER>/<name>.md` (without `.md`)

---

## STEPS

1. Validate path `/ai-memory/PROFILES/<LAYER>/<name>.md`.
2. Read profile.
3. Apply layer-scoped rules:
   - **frontend**: UI architecture, componentization, state mgmt, folder structure, anti-patterns.
   - **backend**: API architecture, services, repositories, security, DTO rules, events, observability.
   - **database**: modeling, migrations, indexing, naming, scalability, forbidden patterns.
4. Update `PROJECT_CONFIG.md` → `active_<layer>_profile`.
5. Run `/audit architecture` scoped to the layer.

---

## OUTPUT

```
<Layer> profile applied: <name>
Layer-scoped violations: <n>
```

---

## INVARIANT

Layer profiles compose with global profile. On conflict: global profile wins unless layer profile is strictly tighter.
