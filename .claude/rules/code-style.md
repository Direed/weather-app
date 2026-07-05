---
description: General TypeScript/React code style for this project
paths:
  - 'src/**'
---

- Components: use arrow function declarations, e.g. `const ComponentName = () => { ... }`.
- State: use React built-ins (`useState`, `useContext`, `useReducer`) for local state in reusable components. Use Redux with Redux Saga as middleware for global store/state.
- File structure: keep components flat under `src/` for now — no `src/features/` or `src/components/`+`src/hooks/` split yet. Redux lives in `src/store/`: `store/index.ts` (store setup), `store/rootSaga.ts`, `store/reducers/` (one file per slice), `store/selectors/` (one file per slice).
- Types, enums, interfaces: prefix with `I`, e.g. `IListItem`.
