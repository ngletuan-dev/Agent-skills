# API Contract Skill (Backend ↔ Frontend)

## Scope
Defines how backend endpoints and frontend API clients/types must stay aligned.

## Canonical sources in this repo
Backend:
- <app>/serializers/*
- <app>/views/*
- <app>/urls.py
Frontend:
- src/api/endpoints/<domain>/*
- src/api/types/<domain>/*
- src/features/<domain>/api/*
- src/features/<domain>/types.ts

## Response shape rules
1) If backend uses pagination for list endpoints:
- Frontend must use src/api/http/paginated.ts utilities (or existing paginated typing).
2) Errors:
- Frontend must route errors through src/api/http/errors.ts and toast context where applicable.
3) IDs:
- Prefer numeric IDs if backend models use them already; do not introduce UUID-only patterns unless requested.

## Mapping requirement (mandatory)
For every new backend endpoint, the agent must create/modify:
- Frontend endpoint wrapper in src/api/endpoints/<domain>/
- Frontend types in src/api/types/<domain>/
And if UI exists:
- Feature API wrapper in src/features/<domain>/api/
- Page/component/hook that calls it

## Versioning
- Do not introduce /v2/ unless explicitly requested.
- Maintain existing URL patterns within each app.