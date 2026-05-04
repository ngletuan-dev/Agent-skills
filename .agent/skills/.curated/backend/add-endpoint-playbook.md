# Backend Add Endpoint Playbook (DRF)

## Goal
Add a new REST endpoint while strictly following repo structure.

## Step-by-step (mandatory)

### 0) Decide correct app
Pick the existing app that owns the domain:
- Education-related: backend/education
- Finance-related: backend/finance
- Org structure: backend/org
- People (clients/profiles): backend/people
- Auth/users/groups: backend/accounts
- Rental orders/items/returns: backend/rental
- Inventory (costumes/stock/maintenance): backend/inventory

### 1) Model changes (if needed)
- Add/modify model in: backend/<app>/models/<entity>.py
- Update backend/<app>/models/__init__.py exports
- Create migration

### 2) Serializer
- Add serializer in: backend/<app>/serializers/<entity>.py
- Keep serializer naming consistent: <Entity>Serializer
- For list vs detail, split if needed (ListSerializer vs DetailSerializer) only if complexity demands.

### 3) View
- Add view in: backend/<app>/views/<entity>.py
- Prefer ViewSet if CRUD
- Prefer APIView for one-off actions (approve, cancel, bulk update)

### 4) URLs
- Wire it in backend/<app>/urls.py
- Only edit backend/dteam/urls.py if the app include is missing

### 5) Permissions
- Apply auth + permission rules (see permissions-and-auth.md)

### 6) Minimal tests
- If change is non-trivial, add tests in backend/<app>/tests.py

## Output contract (backend)
Agent must report:
- touched backend files (paths)
- new endpoints list (method + path)
- any migration created