# PROFILE — indie-game

> Small game project. Iteration speed beats purity. Frame budget and feel win.

---

## ARCHITECTURE
- Scene-driven (Unity/Godot/Unreal style).
- Entity-Component-System where it pays.
- Game systems flat, communicating via events / signals.

## ANTI-HALLUCINATION
- Level: HIGH.
- Asset paths, prefab/scene refs must be verified.

## CONVENTIONS
- One folder per system (`movement/`, `combat/`, `ui/`).
- One scene = one level (or one menu).
- ScriptableObjects / Resources for tunable data.

## WORKFLOW
1. Prototype mechanic in throwaway scene.
2. If it feels right, productionize into system.
3. Add data assets (configurable, no recompile).
4. Playtest. Iterate.

## PRIORITIES
1. Feel / playability.
2. Frame budget (target ms per frame).
3. Memory footprint.
4. Tooling that shortens iteration loop.

## DOCUMENTATION STYLE
- Per system: short markdown with inputs, outputs, hooks.
- Per scene: brief flow diagram.

## ENGINEERING RULES
- Allocations in hot loop = forbidden.
- No GameObject.Find / equivalent in update loops.
- Magic numbers move to data assets.

## ANTI-PATTERNS
- God Manager singletons.
- Update() doing everything.
- Hardcoded balance values in scripts.
