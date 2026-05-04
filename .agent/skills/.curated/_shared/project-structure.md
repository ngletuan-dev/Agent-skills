# Project Structure Map (Source of Truth)

This document is the canonical map of the repo. Do NOT invent new layout patterns.

## Repo root (two main workspaces)
- backend/ : Django + DRF monolith with multiple domain apps
- frontend/ : Vite + React + TypeScript (Untitled UI component library)

## Backend structure (Django/DRF)

### Django project
- backend/manage.py
- backend/dteam/ : project settings + root urls
  - dteam/settings.py
  - dteam/urls.py
  - dteam/asgi.py, dteam/wsgi.py

### Domain apps (existing)
- accounts/
- education/
- finance/
- inventory/
- kanban/
- lms/
- notifications/
- org/
- people/
- products/
- rental/

### Backend app internal conventions (observed in repo)
Within each app, prefer these folders if they already exist:
- models/ (split files by domain object)
- serializers/ (split files similarly)
- views/ (split files similarly)
- urls.py (router/endpoints)
- migrations/
Optional but present:
- services/
- utils/

IMPORTANT:
- If an app already uses models/serializers/views folders, keep using them.
- Do NOT create a new "api/" folder inside backend apps unless the repo already uses it.

## Frontend structure (Vite/React/TS)

### Entry points
- frontend/src/main.tsx
- frontend/src/App.tsx

### Key architecture folders
- src/api/
  - http/ : client.ts, interceptors.ts, errors.ts, paginated.ts, service-url.ts
  - endpoints/ : grouped by domain (accounts, education, finance, org, people, etc.)
  - types/ : typed models grouped by domain
  - schemas/ : zod or validation schemas (existing)
- src/components/
  - (large Untitled UI library lives here; do not restructure)
- src/features/
  - domain feature folders already exist:
    - accounts/, education/, finance/, org/, people/, rentals/
  - each feature typically has:
    - api/, pages/, components/, hooks/, types.ts
- src/pages/ : app-level pages (auth, dashboard, home-screen)
- src/routes/ : routing layer + protected-route
- src/layouts/ : app-shell + auth-layout
- src/contexts/ and src/providers/ : state providers (auth, theme, permissions, toast, etc.)
- src/styles/ : tailwind + global styles
- src/utils/ : shared utilities

IMPORTANT:
- Prefer putting domain UI work in src/features/<domain>/...
- Prefer putting low-level API calls in src/api/endpoints/<domain>/...
- Do NOT add a second competing feature structure.

## Cross-cutting mapping (backend app ↔ frontend feature)
Use these pairings by default:
- backend/accounts ↔ frontend/src/features/accounts + src/api/endpoints/accounts
- backend/education ↔ frontend/src/features/education + src/api/endpoints/education
- backend/finance ↔ frontend/src/features/finance + src/api/endpoints/finance
- backend/org ↔ frontend/src/features/org + src/api/endpoints/org
- backend/people ↔ frontend/src/features/people + src/api/endpoints/people
- backend/rental ↔ frontend/src/features/rentals + src/api/endpoints (rentals.ts / rentals folder as existing)

If adding a new domain:
- Backend: add a new Django app (only if explicitly requested).
- Frontend: add under src/features/<new-domain> and src/api/endpoints/<new-domain>.