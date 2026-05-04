# Backend Routing & URLs Skill

## Scope
Standardize how endpoints are exposed across apps.

## App-level URLs
Each app has <app>/urls.py.
Rules:
1) Add new routes ONLY to that app’s urls.py.
2) Prefer DRF routers for ViewSets if the app already uses routers.
3) Include app urls in backend/dteam/urls.py only if not already included.

## Project-level urls
backend/dteam/urls.py is only for:
- include() of app urls
- admin
- auth endpoints if centralized

## Output contract
Any new API endpoint must have:
- view implementation
- serializer
- url route
- (optional) permissions