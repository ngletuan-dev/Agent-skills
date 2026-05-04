# Frontend Routing & Navigation Skill

## Scope
Ensure new pages are reachable and consistent.

## Where routing lives
- src/routes/routes.tsx
- src/routes/protected-route.tsx
- App shell navigation in src/components/application/app-navigation/*

## Rules
1) If a page requires login:
- Route must be protected via protected-route.tsx (or existing auth gating).
2) Navigation updates:
- If adding a major feature page, add a nav item in app navigation config/pattern currently used.
3) Do not add a second routing library or pattern.

## Output contract
Agent must list:
- new routes added
- navigation items updated (if any)