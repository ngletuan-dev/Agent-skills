# Naming & Versioning Skill

## Backend naming
- App: lowercase (existing)
- Models: PascalCase
- Serializer: <Model>Serializer
- View: <Model>ViewSet or <Action>APIView (follow existing style in app)
- Files: snake_case.py

## Frontend naming
- Files are mostly kebab-case in src/features and src/components.
- React components: PascalCase.
- API wrapper files match domain naming already present in src/api/endpoints.

## Endpoint naming
- Prefer plural resources for collections:
  - /students/, /courses/, /classes/, /events/
- Use nested routes only when the repo already uses them in the same domain.

## Imports / exports
Frontend:
- If a domain has src/api/endpoints/<domain>/index.ts, update it.
- Same for src/api/types/<domain>/index.ts and src/features/<domain>/api/index.ts (if present).