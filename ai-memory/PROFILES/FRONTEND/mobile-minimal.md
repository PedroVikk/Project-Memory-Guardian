# FRONTEND PROFILE — mobile-minimal

> Smallest viable mobile profile. React Native / Flutter / native — same rules.

---

## UI ARCHITECTURE
- Screen-driven.
- One folder per screen.
- Shared widgets only when used ≥ 2 screens.

## COMPONENTIZATION
- Screen container = layout + composition.
- Leaf components stateless.

## STATE MANAGEMENT
- Local first.
- Lift to a small global store only when shared across screens.

## FOLDER STRUCTURE
```
src/
  screens/
    <Screen>/
      index.tsx | screen.dart
      components/
  shared/
  navigation/
  services/
```

## ANTI-PATTERNS
- Network calls inside leaf components.
- Heavy state libs for 3 screens.
- Platform-specific code without an abstraction.

## DOCUMENTATION STYLE
- One README at root with screen list + navigation graph.
