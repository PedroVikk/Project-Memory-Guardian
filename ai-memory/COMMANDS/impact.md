# /impact

> Analyze blast radius of a proposed or completed change.

---

## PURPOSE

Surface direct + indirect + architectural impacts BEFORE shipping risky changes.

---

## INPUT

- file(s) changed OR feature description
- (optional) diff

---

## CHECKS

### 1. Direct impact
- Which module owns the change?
- What does the module export?

### 2. Indirect impact
- Which modules depend on the changed module?
- Which flows traverse it?

### 3. Architectural impact
- Does the change cross a layer boundary?
- Does it violate `ARCHITECTURE.md` rules?
- Does it introduce a forbidden dependency?

### 4. Contract impact
- Does any public function signature change?
- Any breaking change to types / DTOs?

### 5. API impact
- Endpoint added / removed / signature changed?
- Auth scope affected?
- Versioning required?

### 6. Database impact
- Schema change?
- Migration required (backward-compatible? destructive?)?
- Index / query plan affected?

### 7. Auth impact
- New permission / role?
- New protected route / resource?

### 8. Websocket / event impact
- Event added / payload changed?
- Subscribers affected?

### 9. Dependency impact
- New external dep?
- Version bump?
- License / security review needed?

---

## OUTPUT

Write `/ai-memory/REPORTS/impact-<YYYY-MM-DD>-<slug>.md`:

```
# IMPACT — <slug>

## CHANGE
<summary>

## DIRECT
- <module / file>

## INDIRECT
- <module> — <why affected>

## ARCHITECTURAL
- <boundary / rule>

## CONTRACTS
- <broken / changed>

## API
- <added / removed / changed>

## DATABASE
- <migration / index>

## AUTH
- <change>

## EVENTS
- <change>

## DEPENDENCIES
- <added / bumped>

## RISK LEVEL
LOW | MEDIUM | HIGH | CRITICAL

## MITIGATIONS
1. <action>
```

---

## FAILURE

- Unknown dependents → mark `UNKNOWN — TODO INVESTIGATE` and request a `/audit architecture`.
