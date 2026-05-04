# Untitled UI Structure Skill (Frontend)

## Scope
This repo already contains a large Untitled UI component library under:
- src/components/* (application, base, composite, foundations, marketing, shared-assets, etc.)

## Non-negotiable rules
1) Do NOT reorganize the Untitled UI component library.
2) Prefer reusing existing components from:
- src/components/composite/* for page-level building blocks (data-table, filter-bar, page-header, resource-crud-panel)
- src/components/application/* for navigation, modals, pagination, etc.
- src/components/base/* for low-level primitives (inputs, select, button, etc.)

## Where to add custom app-specific UI
- Add domain-specific UI in src/features/<domain>/components/
- Add reusable app-specific wrappers in src/components/composite or src/components/application ONLY if:
  - It is reused by 2+ domains
  - It matches existing naming conventions in those folders

## UX consistency checklist
Any CRUD/list page should, by default, use:
- page-header (title + actions)
- filter-bar (search/filters)
- data-table (table view)
- pagination (if backend is paginated)
- empty-state + loading-indicator + toast for errors (existing contexts/providers)

## Output contract
When implementing UI:
- Prefer composition over new primitives.
- Document which existing Untitled UI components were reused.