# FRONTEND PROFILE — flutter-clean

> Flutter app under Clean Architecture. Domain pure, widgets dumb.

---

## UI ARCHITECTURE
- Layers: `domain / data / presentation`.
- `presentation/` = widgets + state notifiers (Riverpod / Bloc).
- `data/` = repositories implementing domain ports.
- `domain/` = entities, use cases, port interfaces. Pure Dart.

## COMPONENTIZATION
- One widget per file.
- Stateless by default.
- Split when widget tree > ~80 lines.
- Shared widgets under `presentation/common/`.

## STATE MANAGEMENT
- Riverpod (preferred) or Bloc — pick one, stick to it.
- One provider/bloc per use case.
- No `setState` outside leaf widgets.

## FOLDER STRUCTURE
```
lib/
  core/
  features/
    <feature>/
      domain/
      data/
      presentation/
```

## ANTI-PATTERNS
- Business logic inside widgets.
- Direct HTTP calls from widgets.
- Global mutable singletons.
- `BuildContext` passed to non-widget layers.

## DOCUMENTATION STYLE
- Per feature: `README.md` describing screens, providers, repos, use cases.
- Public widgets: dartdoc on constructor.
