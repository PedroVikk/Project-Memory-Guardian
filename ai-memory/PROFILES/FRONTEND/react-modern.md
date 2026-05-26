# FRONTEND PROFILE — react-modern

> Modern React (18+). Server components where applicable, hooks-first, typed props, colocation.

---

## UI ARCHITECTURE
- App Router (Next.js) or Vite + React Router.
- Server components for data fetch where supported; client components for interactivity.
- Co-locate component + styles + tests in one folder.

## COMPONENTIZATION
- One component per file. PascalCase filename.
- Split when JSX > ~100 lines OR > 3 responsibilities.
- Compose via children + small slot components.
- Shared primitives under `components/ui/`.

## STATE MANAGEMENT
- Local: `useState` / `useReducer`.
- Server cache: TanStack Query or RTK Query.
- Global UI: Zustand or Context (small surface).
- No Redux unless legacy or strong reason.

## FOLDER STRUCTURE
```
src/
  app/             # routes (Next) or main entry
  components/
    ui/            # primitives
    <feature>/
  hooks/
  lib/             # framework-agnostic utils
  features/
    <feature>/
      api.ts
      hooks.ts
      <Component>.tsx
```

## ANTI-PATTERNS
- Prop drilling > 3 levels (use context or composition).
- `useEffect` for derivable state.
- Untyped props (`any`, missing prop types).
- Inline functions / objects causing re-renders in hot paths (wrap with `useMemo` / `useCallback`).
- Fetching in `useEffect` when server cache lib is available.

## DOCUMENTATION STYLE
- Per feature: `README.md` with routes, components, hooks, API surface.
- Storybook entries for shared `ui/` primitives.
