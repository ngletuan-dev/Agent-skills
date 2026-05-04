# Codex Instructions

This repository is a skill library for coding agents. The source of truth is the
`.agent/skills` tree.

## Start Here

Before making implementation changes, read:

- `.agent/skills/.curated/index.md`
- `.agent/skills/.curated/_shared/project-structure.md`
- `.agent/skills/.curated/_shared/repo-guardrails.md`
- `.agent/skills/.curated/_shared/definition-of-done.md`

Use additional skills only when they match the task. Do not load unrelated
reference files into context.

## Mandatory Work Contract

For any code or documentation change:

1. State the files you expect to create or modify.
2. Keep changes inside the approved structure described by the relevant skill.
3. Do not introduce competing folder patterns.
4. Preserve existing naming conventions.
5. End with the relevant Definition of Done checklist.

## Skill Selection

- Backend Django/DRF work: use `.curated/backend/`.
- Frontend Vite/React/TypeScript work: use `.curated/frontend/`.
- Backend/frontend endpoint alignment: use `.curated/_shared/api-contract.md`.
- UI/UX design work: use `.agent/skills/ui-ux-pro-max/` and, when useful,
  `.curated/frontend-untitledui-design/`.
- Figma-to-code work: use `.curated/figma/` or
  `.curated/figma-implement-design/`.
- OpenAI API or Apps SDK work: use `.curated/openai-docs/` and
  `.curated/chatgpt-apps/`.
- PDF work: use `.curated/pdf/`.
- Security-specific reviews or reports: use the matching security skill only
  when explicitly requested.
- Creating or updating skills: use `.system/skill-creator/`.
- Installing skills: use `.system/skill-installer/`.

## Architecture Guardrails

Do not move, rename, or restructure existing application architecture. For the
target Dteam app conventions:

- Backend models belong in `<app>/models/`.
- Backend serializers belong in `<app>/serializers/`.
- Backend views belong in `<app>/views/`.
- Backend routes belong in `<app>/urls.py`.
- Frontend endpoint wrappers belong in `src/api/endpoints/<domain>/`.
- Frontend API types belong in `src/api/types/<domain>/`.
- Frontend feature UI belongs in `src/features/<domain>/`.
- Low-level HTTP behavior belongs in `src/api/http/`.

Do not add hardcoded base URLs, duplicate API clients, alternate frontend API
folders, or new auth schemes unless explicitly requested.

## Quality Bar

- Keep skills concise and use progressive disclosure.
- Prefer scripts for deterministic, repeatable, or fragile tasks.
- Prefer references for long framework- or domain-specific guidance.
- Reuse project components, design tokens, API helpers, and routing patterns.
- For new frontend data views, include loading, empty, and error states.
- For endpoint work, keep backend serializers/views/routes and frontend
  endpoint wrappers/types synchronized.
- Run the relevant checks when available, or state why they were not run.
