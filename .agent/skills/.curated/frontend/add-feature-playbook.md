# Frontend Add Feature Playbook (Pages/Components/Hooks)

## Goal
Add UI for a domain feature without breaking the existing architecture.

## Step-by-step (mandatory)

### 0) Place files correctly
Domain feature work goes in:
- src/features/<domain>/
  - pages/
  - components/
  - hooks/
  - api/
  - types.ts

### 1) Create a page
- Add page in src/features/<domain>/pages/
- Follow existing patterns in that domain’s pages/shared.tsx (if present)
- Must include: loading + empty + error states

### 2) Use Untitled UI components
Prefer existing:
- src/components/composite/page-header
- src/components/composite/filter-bar
- src/components/composite/data-table
- src/components/application/modals/modal
- src/components/application/pagination

### 3) Hook design
- Put data fetching logic in src/features/<domain>/hooks/
- Avoid calling API directly inside page render unless the repo already does so in that feature.

### 4) Export and route
- Ensure the route is added via src/routes/routes.tsx (or the current router pattern).

## Output contract (UI)
Agent must report:
- new route(s)
- which feature page(s) were added
- which Untitled UI components were reused