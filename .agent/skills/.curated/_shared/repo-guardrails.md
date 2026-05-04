# Repo Guardrails (Non-negotiable)

## 1) Do not break the existing architecture
- Do NOT move folders.
- Do NOT rename established directories (models/, serializers/, views/, features/, api/).
- Do NOT introduce alternative parallel patterns (e.g., a new "services/api" on frontend).

## 2) File placement rules
### Backend
- Models go in: <app>/models/*.py (following existing split pattern).
- Serializers go in: <app>/serializers/*.py
- Views go in: <app>/views/*.py
- URLs go in: <app>/urls.py and project root urls in backend/dteam/urls.py if needed.

### Frontend
- Domain-specific UI pages: src/features/<domain>/pages/
- Domain components: src/features/<domain>/components/
- Domain hooks: src/features/<domain>/hooks/
- Domain API wrappers: src/features/<domain>/api/ OR src/api/endpoints/<domain> (follow existing in that domain)
- Low-level HTTP client behavior: src/api/http/* only

## 3) No silent coupling
- No hardcoded base URLs: use src/api/http/service-url.ts
- No bypassing auth context: use existing auth provider / interceptors

## 4) Keep naming consistent
Backend:
- snake_case file names
- Model: PascalCase, Serializer: PascalCase + Serializer, ViewSet: PascalCase + ViewSet
Frontend:
- kebab-case for file names already used in repo
- React components: PascalCase

## 5) Minimum UX states (frontend)
Any new page with data fetching must include:
- loading state
- empty state
- error state (using existing toast or error utilities)

## 6) Touch list requirement
Before writing code, the agent must explicitly list:
- files to be created
- files to be modified
- files it will not touch