# PROFILE — mobile-startup

> Ship-fast mobile project. Lean architecture, pragmatic rules, hard focus on time-to-store.

---

## ARCHITECTURE
- Feature-first folders (`features/<name>/`).
- Light layering: `presentation / domain / data` only where it pays.
- Skip enterprise abstractions (no DI containers, no CQRS, no events bus).
- Single shared backend client per app.

## ANTI-HALLUCINATION
- Level: HIGH.
- All API calls must reference a real endpoint in `/ai-memory/API/`.

## CONVENTIONS
- One screen = one folder.
- Components scoped to a feature unless used by ≥ 2.
- Local state by default; lift only when shared.

## WORKFLOW
1. Define screen + happy path.
2. Wire data fetch.
3. Cover edge states (loading, empty, error).
4. Ship. Iterate.

## PRIORITIES
1. Time to first user.
2. Crash-free sessions.
3. Bundle size.
4. Test coverage on critical flows only.

## DOCUMENTATION STYLE
- Per feature: one `README.md` inside the feature folder.
- One ADR per architectural pivot.

## ENGINEERING RULES
- No premature abstraction.
- No global state libs until pain proven.
- Native modules only when JS/Dart cannot.

## ANTI-PATTERNS
- God screens (> 300 LOC).
- Cross-feature imports.
- Hidden network calls inside UI components.
