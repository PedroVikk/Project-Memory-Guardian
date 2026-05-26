# FRONTEND PROFILE — game-ui

> In-game UI. HUDs, menus, dialogues. Frame-budget aware.

---

## UI ARCHITECTURE
- UI as a layer separate from gameplay.
- Driven by game state (read-only view).
- Input dispatched to gameplay via events / commands.
- No game logic in UI scripts.

## COMPONENTIZATION
- Reusable widgets: `Button`, `Panel`, `Tooltip`, `Bar`.
- Screen-level containers: `MainMenu`, `HUD`, `PauseMenu`.
- Data templates (ScriptableObjects / resources) for skinning.

## STATE MANAGEMENT
- UI reads from a UI-facing read model.
- Updates batched per frame.
- No per-frame allocation in update path.

## FOLDER STRUCTURE
```
ui/
  widgets/
  screens/
  themes/
  data/
```

## ANTI-PATTERNS
- Querying world state directly from UI scripts.
- Animations driving gameplay state.
- String-based UI lookups in hot loops.
- Allocations in `Update` / `_Process`.

## DOCUMENTATION STYLE
- Per screen: short doc with inputs (events listened) and outputs (events emitted).
- Theme/skin notes per widget.
