# Claude Instructions

This repository contains agent skills. Treat `.agent/skills` as the operating
manual and use the smallest relevant set of skill files for the task.

## Required Entry Point

Start with `.agent/skills/.curated/index.md`. It points to the mandatory shared
rules:

- `.agent/skills/.curated/_shared/project-structure.md`
- `.agent/skills/.curated/_shared/repo-guardrails.md`
- `.agent/skills/.curated/_shared/definition-of-done.md`

If the task touches backend/frontend behavior, also read the matching backend,
frontend, and API-contract files before editing.

## How To Use The Skill Tree

Skills use progressive disclosure:

1. Use the `name` and `description` frontmatter in `SKILL.md` to decide whether
   the skill applies.
2. Read the body of `SKILL.md` only after the skill is relevant.
3. Read `references/`, run `scripts/`, or use `assets/`, `data/`, and `themes/`
   only when the task requires those resources.

Avoid loading large unrelated references. The goal is accurate behavior with
minimal context.

## Work Contract

Before changing files, say which paths will be created or modified. Then:

- Stay inside the architecture described by the selected skills.
- Do not invent parallel backend, frontend, API, routing, or auth patterns.
- Keep naming consistent with the existing project conventions.
- Update both sides of the backend/frontend contract when API behavior changes.
- Finish with the relevant Definition of Done checklist.

## Skill Map

- Shared rules: `.agent/skills/.curated/_shared/`
- Backend Django/DRF: `.agent/skills/.curated/backend/`
- Frontend Vite/React/TypeScript/Untitled UI: `.agent/skills/.curated/frontend/`
- Production frontend design: `.agent/skills/.curated/frontend-untitledui-design/`
- UI/UX search and design systems: `.agent/skills/ui-ux-pro-max/`
- Figma MCP and Figma implementation: `.agent/skills/.curated/figma/` and
  `.agent/skills/.curated/figma-implement-design/`
- OpenAI docs and ChatGPT Apps SDK: `.agent/skills/.curated/openai-docs/` and
  `.agent/skills/.curated/chatgpt-apps/`
- PDF processing: `.agent/skills/.curated/pdf/`
- Security reviews, ownership, and threat modeling:
  `.agent/skills/.curated/security-*`
- Theme application: `.agent/skills/.curated/theme-factory/`
- React and Next.js performance: `.agent/skills/.curated/vercel-react-best-practices/`
- Skill authoring: `.agent/skills/.system/skill-creator/`
- Skill installation: `.agent/skills/.system/skill-installer/`

## Target Application Conventions

The curated shared rules describe a Django/DRF backend and Vite/React/TypeScript
frontend.

Backend:

- Use the existing domain app when possible.
- Put models in `<app>/models/`.
- Put serializers in `<app>/serializers/`.
- Put views in `<app>/views/`.
- Put routes in `<app>/urls.py`.
- Require authentication for non-public endpoints.
- Apply permission checks for mutating endpoints.

Frontend:

- Put low-level HTTP code in `src/api/http/`.
- Put endpoint wrappers in `src/api/endpoints/<domain>/`.
- Put API types in `src/api/types/<domain>/`.
- Put feature UI in `src/features/<domain>/`.
- Reuse existing Untitled UI components before creating new primitives.
- Include loading, empty, and error states for data-fetching pages.

## Skill Maintenance

When creating or updating a skill:

- Keep `SKILL.md` concise and action-oriented.
- Put detailed docs in `references/`.
- Put repeatable helpers in `scripts/`.
- Put reusable output resources in `assets/`.
- Add or update `agents/openai.yaml` when UI metadata is needed.
- Do not add extra documentation files inside individual skill folders unless a
  skill explicitly requires them.

Generated runtime artifacts such as `__pycache__` are not source skill content.
