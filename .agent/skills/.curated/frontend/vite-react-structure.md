# Frontend Structure Skill (Vite + React + TypeScript)

## Scope
Enforces where to put code in frontend to match the current architecture.

## Canonical locations

### API layer
- Low-level HTTP: src/api/http/*
  - client.ts, interceptors.ts, errors.ts, paginated.ts, service-url.ts
- Endpoint wrappers: src/api/endpoints/<domain>/*
- Domain types: src/api/types/<domain>/*
- Schemas: src/api/schemas/* (only if needed)

### Feature layer (preferred for UI work)
- src/features/<domain>/
  - api/ (feature-level API composition that calls src/api/endpoints)
  - pages/
  - components/
  - hooks/
  - types.ts (feature-specific types/re-exports)

### App shell
- Routes: src/routes/*
- Layouts: src/layouts/*
- Providers: src/providers/*
- Contexts: src/contexts/*
- Shared UI components: src/components/* (DO NOT restructure Untitled UI library)

## Rules
1) If adding a new screen for an existing domain:
- Put it in src/features/<domain>/pages/
- Reuse existing shared page patterns in that domain’s pages/shared.tsx if present.

2) If adding a new API call:
- Prefer src/api/endpoints/<domain>/... (keep consistent with existing domain endpoints)
- Update types in src/api/types/<domain>/...
- If the feature already has a wrapper in src/features/<domain>/api, expose it there too.

3) Do not duplicate API clients
- Do NOT create new axios instances unless the repo already does in src/api/http/client.ts.

4) Naming
- Keep file naming consistent with existing: mostly kebab-case in src/features and src/components.

## Output contract (frontend)
Any feature work must list touched paths and ensure:
- types updated
- endpoint wrapper updated
- page/component/hook updates applied in correct folders