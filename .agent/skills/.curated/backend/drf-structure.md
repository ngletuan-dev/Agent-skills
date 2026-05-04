# Backend DRF Structure Skill (Django)

## Scope
This skill enforces how to add/modify backend features without breaking the existing app layout.

## Existing pattern in this repo (must follow)
Each domain app typically contains:
- models/ (split by file)
- serializers/ (split by file)
- views/ (split by file)
- urls.py

Examples:
- education/models/*.py, education/serializers/*.py, education/views/*.py, education/urls.py
- finance/models/*.py, finance/serializers/*.py, finance/views/*.py, finance/urls.py
- org/models/*.py, org/serializers/*.py, org/views/*.py, org/urls.py
- people/models/*.py, people/serializers/*.py, people/views/*.py, people/urls.py

## Rules
1) Add new model:
- Put it in the correct app under <app>/models/<thing>.py
- Export it in <app>/models/__init__.py if the app uses that pattern (it does).

2) Add new endpoint:
- Create serializer in <app>/serializers/<thing>.py (or extend existing file).
- Create view (APIView/ViewSet) in <app>/views/<thing>.py.
- Wire route in <app>/urls.py.
- Only modify backend/dteam/urls.py if the project-level includes are missing.

3) Where to put shared logic
- Prefer <app>/services/ for business logic if the app already has services/.
- Prefer <app>/utils/ for small helpers if the app already has utils/.
- Avoid creating new top-level "common" packages unless explicitly requested.

## Output contract (backend)
Any backend change must include:
- updated serializer(s)
- updated view(s)
- updated urls.py (if endpoints change)
- updated types on frontend later (not in this file, but noted)

## Safety checks
- Do not add new dependencies casually (requirements.txt / pyproject.toml).
- Do not introduce a different auth method; use existing accounts/auth patterns.