# Frontend Add Endpoint Playbook (API + Types)

## Goal
For every backend endpoint, create a typed frontend wrapper and types.

## Step-by-step (mandatory)

### 1) Identify domain folder
Use existing domain folders in src/api/endpoints:
- accounts/, education/, finance/, org/, people/
Or existing single files:
- products.ts, rentals.ts (match current repo pattern)

### 2) Add endpoint wrapper
- Create/update: src/api/endpoints/<domain>/<resource>.ts
- Export from: src/api/endpoints/<domain>/index.ts (if exists)
- Use the existing HTTP client in src/api/http/client.ts + interceptors.

### 3) Add types
- Create/update: src/api/types/<domain>/<resource>.ts
- Export from: src/api/types/<domain>/index.ts (if exists)
- Keep naming consistent with existing types in that domain.

### 4) Update feature-level API (if feature exists)
If there is a feature folder:
- src/features/<domain>/api/<resource>.ts
Expose convenience functions for pages/hooks.

### 5) Error and pagination
- Use src/api/http/errors.ts for standardized errors.
- For list endpoints, use src/api/http/paginated.ts typing/helpers.

## Output contract (frontend API)
Agent must report:
- touched frontend API files
- the function signatures exported (TS)
- the corresponding backend endpoint it maps to