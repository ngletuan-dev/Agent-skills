# Backend Permissions & Auth Skill

## Scope
Enforce secure defaults.

## Rules
1) Any non-public endpoint must require authentication.
2) If an endpoint modifies data (POST/PUT/PATCH/DELETE):
- Apply permission checks (is_staff/is_manager/ownership) consistent with accounts app.
3) Do not invent a new auth scheme.
- Use existing auth views/patterns from backend/accounts/views/auth_views.py and frontend auth context.

## Implementation guidance
- Prefer DRF permission classes.
- Prefer filtering by request.user where ownership is expected.
- Avoid exposing sensitive fields in serializers by default.