---
description: Analyze blast radius of a proposed or completed change across nine axes.
argument-hint: [change description or file paths]
---

# /impact

Surface direct + indirect + architectural impacts BEFORE shipping risky changes.

Input: file(s) changed OR feature description (from argument or ask user).

## CHECKS

1. **Direct** — which module owns the change? what does it export?
2. **Indirect** — which modules depend on the changed module? which flows traverse it?
3. **Architectural** — crosses layer boundary? violates `ARCHITECTURE.md`? introduces forbidden dep?
4. **Contract** — public signature change? breaking change to types / DTOs?
5. **API** — endpoint added/removed/changed? auth scope affected? versioning required?
6. **Database** — schema change? migration required (backward-compatible? destructive?)? index / query plan?
7. **Auth** — new permission / role? new protected resource?
8. **Websocket / event** — event added / payload changed? subscribers affected?
9. **Dependency** — new external dep? version bump? license / security review needed?

## OUTPUT

Write `ai-memory/REPORTS/impact-<YYYY-MM-DD>-<slug>.md`:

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

Unknown dependents → mark `UNKNOWN — TODO INVESTIGATE` and recommend `/audit-architecture`.
