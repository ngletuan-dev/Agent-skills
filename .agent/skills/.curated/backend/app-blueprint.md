# Backend App Blueprint Skill (Django/DRF)

## When to create a new app
Only create a new Django app when:
- The domain is truly new AND not a submodule of existing apps.

Existing domains already present:
accounts, education, finance, inventory, org, people, rental, ...

If adding "wardrobe rental" features:
- Prefer: inventory/ + rental/ extension, unless explicitly requested to split.

## App internal layout (must match repo)
If you add a new app (explicitly requested), it MUST use:
- models/
- serializers/
- views/
- urls.py
- migrations/

Optional:
- services/
- utils/

## Required wiring
- Add app to INSTALLED_APPS
- Include app urls in backend/dteam/urls.py
- Keep endpoints consistent with other apps’ router style