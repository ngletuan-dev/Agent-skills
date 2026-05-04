# Definition of Done (DoD)

## Backend DoD
- Migrations created (if model changes) and applied cleanly.
- Admin/serializer/view imports do not break.
- Endpoints wired through <app>/urls.py and included in backend/dteam/urls.py if necessary.
- Permissions/auth enforced for any non-public endpoint.
- Tests updated/added if a behavior change is non-trivial.

## Frontend DoD
- TypeScript types updated (src/api/types or feature types).
- API layer updated (src/api/endpoints and/or src/features/<domain>/api).
- UI has loading + empty + error states.
- Lint/typecheck passes (no obvious TS errors).
- Routes updated if new pages are added (src/routes/routes.tsx or existing routing system).

## Documentation DoD
- If a new endpoint is added, update the relevant frontend endpoint wrapper and types.
- If a new domain feature is added, update navigation/routing appropriately.