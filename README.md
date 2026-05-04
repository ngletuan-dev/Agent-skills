# Agent Skills Repository

This repository stores reusable agent skills under `.agent/skills`. A skill is a
self-contained instruction package that helps an AI coding agent behave like a
specialist for a specific domain, workflow, codebase convention, or toolchain.

The repository is intentionally small at the root. The real behavior lives in
the skill tree.

## Repository Layout

```text
.
+-- .agent/
|   +-- skills/
|       +-- .curated/
|       |   +-- _shared/
|       |   +-- backend/
|       |   +-- frontend/
|       |   +-- chatgpt-apps/
|       |   +-- figma/
|       |   +-- figma-implement-design/
|       |   +-- frontend-untitledui-design/
|       |   +-- openai-docs/
|       |   +-- pdf/
|       |   +-- security-best-practices/
|       |   +-- security-ownership-map/
|       |   +-- security-threat-model/
|       |   +-- theme-factory/
|       |   +-- vercel-react-best-practices/
|       |   +-- index.md
|       +-- .system/
|       |   +-- skill-creator/
|       |   +-- skill-installer/
|       +-- ui-ux-pro-max/
+-- CODEX.md
+-- CLAUDE.md
+-- LICENSE
+-- README.md
+-- skills-lock.json
```

## How Skills Work

Each skill is a folder with a required `SKILL.md` file and optional supporting
resources. The agent should load only what is needed for the current task.

```text
skill-name/
+-- SKILL.md          # Required trigger metadata and core workflow
+-- agents/           # Optional UI metadata, usually openai.yaml
+-- references/       # Optional detailed docs loaded only when relevant
+-- scripts/          # Optional deterministic helpers
+-- assets/           # Optional files used by the generated output
+-- data/             # Optional searchable or structured knowledge
+-- themes/           # Optional theme definitions
```

Skill loading follows progressive disclosure:

1. `name` and `description` in `SKILL.md` frontmatter are the trigger metadata.
2. The body of `SKILL.md` is read only after the skill is relevant.
3. `references/`, `scripts/`, `assets/`, `data/`, and `themes/` are used only
   when the task needs them.

This keeps agent context small while still giving access to detailed workflows.

## Primary Agent Entry Point

For this repository, `.agent/skills/.curated/index.md` is the main index for
project behavior. It requires agents to follow:

- `.agent/skills/.curated/_shared/project-structure.md`
- `.agent/skills/.curated/_shared/repo-guardrails.md`
- `.agent/skills/.curated/_shared/definition-of-done.md`

Before implementation work, agents must identify the files they expect to touch,
stay inside the approved structure, avoid new competing folder patterns, and end
with the relevant Definition of Done checklist.

## Curated Skills

The `.curated` directory contains reusable project and domain skills.

| Area | Path | Purpose |
| --- | --- | --- |
| Shared project rules | `.curated/_shared/` | Canonical architecture map, repo guardrails, API contract, naming rules, and Definition of Done. |
| Backend | `.curated/backend/` | Django REST Framework structure, endpoint workflow, app blueprint, routing, permissions, and auth rules. |
| Frontend | `.curated/frontend/` | Vite, React, TypeScript, Untitled UI, routes, feature placement, typed API wrappers, and UI state requirements. |
| Frontend design | `.curated/frontend-untitledui-design/` | Production-grade UI design guidance for distinctive web interfaces. |
| ChatGPT Apps | `.curated/chatgpt-apps/` | Apps SDK planning, scaffolding, MCP server/widget patterns, validation, and docs-first workflow. |
| OpenAI docs | `.curated/openai-docs/` | Official OpenAI documentation workflow for current API and platform guidance. |
| Figma | `.curated/figma/` | Figma MCP usage, design context, screenshots, assets, and project-convention translation. |
| Figma implementation | `.curated/figma-implement-design/` | Step-by-step Figma-to-code workflow for 1:1 visual fidelity. |
| PDF | `.curated/pdf/` | PDF reading, writing, splitting, merging, forms, validation, and helper scripts. |
| Security best practices | `.curated/security-best-practices/` | Language/framework-specific secure coding and security review guidance. |
| Security ownership map | `.curated/security-ownership-map/` | Git-history ownership analysis, bus factor, sensitive-code ownership, and graph exports. |
| Security threat model | `.curated/security-threat-model/` | Repository-grounded AppSec threat modeling workflow and report format. |
| Theme factory | `.curated/theme-factory/` | Reusable visual themes for slides, docs, reports, and web artifacts. |
| React best practices | `.curated/vercel-react-best-practices/` | Vercel React and Next.js performance rules across async, bundle, server, client, rendering, and JavaScript categories. |

## Detailed Inventory

Important files and resource groups inside `.agent/skills`:

- `.curated/index.md`: The top-level internal skills index and mandatory output
  contract.
- `.curated/_shared/api-contract.md`: Backend-to-frontend API alignment rules.
- `.curated/_shared/definition-of-done.md`: Backend, frontend, and
  documentation completion checklist.
- `.curated/_shared/naming-and-versioning.md`: Backend, frontend, endpoint, and
  export naming conventions.
- `.curated/_shared/project-structure.md`: Canonical backend/frontend structure
  map.
- `.curated/_shared/repo-guardrails.md`: Non-negotiable architecture and file
  placement rules.
- `.curated/backend/*.md`: DRF app layout, endpoint creation, routing, app
  creation, and permissions/auth guidance.
- `.curated/frontend/*.md`: Frontend API wrappers, feature pages, routing,
  navigation, Vite/React structure, and Untitled UI usage.
- `.curated/chatgpt-apps/`: Apps SDK `SKILL.md`, OpenAI agent metadata,
  references for app archetypes, docs workflow, state sync, repo validation,
  search/fetch standards, upstream examples, `window.openai` patterns, and the
  `scripts/scaffold_node_ext_apps.mjs` fallback scaffold.
- `.curated/figma/`: Figma MCP skill, MCP setup/tool references, agent metadata,
  and Figma image/icon assets.
- `.curated/figma-implement-design/`: Figma-to-code implementation skill, agent
  metadata, and Figma assets.
- `.curated/frontend-untitledui-design/SKILL.md`: Creative frontend design
  guidance for polished production interfaces.
- `.curated/openai-docs/`: OpenAI documentation skill, agent metadata, and
  OpenAI assets.
- `.curated/pdf/`: PDF skill, forms/reference docs, and helper scripts for
  conversion, form extraction, fillable fields, annotations, and validation
  images.
- `.curated/security-best-practices/`: Security review skill with reference
  guidance for Go, Python/Django/FastAPI/Flask, JavaScript/TypeScript,
  Next.js, React, Vue, Express, and jQuery.
- `.curated/security-ownership-map/`: Git ownership analysis skill, Neo4j import
  reference, and scripts for building, querying, and summarizing ownership
  graphs.
- `.curated/security-threat-model/`: Threat modeling skill with prompt template
  and controls/assets references.
- `.curated/theme-factory/`: Theme skill, showcase PDF, and ten theme files:
  Arctic Frost, Botanical Garden, Desert Rose, Forest Canopy, Golden Hour,
  Midnight Galaxy, Modern Minimalist, Ocean Depths, Sunset Boulevard, and Tech
  Innovation.
- `.curated/vercel-react-best-practices/`: React/Next.js performance skill,
  README, AGENTS compiled guide, and rule files grouped by `async-`, `bundle-`,
  `server-`, `client-`, `rerender-`, `rendering-`, `js-`, and `advanced-`
  prefixes.
- `.system/skill-creator/`: Skill authoring workflow, OpenAI metadata
  reference, and scripts for initialization, metadata generation, and quick
  validation.
- `.system/skill-installer/`: Skill installation workflow, agent metadata,
  installer assets, and GitHub/list/install helper scripts.
- `ui-ux-pro-max/`: Custom UI/UX skill with `data/*.csv`,
  `data/stacks/*.csv`, and Python search/design-system scripts.

## Shared Project Rules

The shared rules describe a target application architecture with two main
workspaces:

- `backend/`: Django and Django REST Framework monolith with domain apps.
- `frontend/`: Vite, React, TypeScript, and Untitled UI.

Backend conventions:

- Domain code belongs in the owning app, such as `accounts`, `education`,
  `finance`, `inventory`, `org`, `people`, or `rental`.
- Models go in `<app>/models/`, serializers in `<app>/serializers/`, views in
  `<app>/views/`, and routes in `<app>/urls.py`.
- Project-level routing in `backend/dteam/urls.py` should only be changed when
  an app include is missing.
- Non-public endpoints require authentication and mutating endpoints require
  permission checks.

Frontend conventions:

- Low-level HTTP behavior belongs in `src/api/http/`.
- Endpoint wrappers belong in `src/api/endpoints/<domain>/`.
- Shared API types belong in `src/api/types/<domain>/`.
- Domain UI belongs in `src/features/<domain>/`.
- New data-fetching pages must include loading, empty, and error states.
- Existing Untitled UI components should be reused before new primitives are
  introduced.

Backend and frontend must stay aligned through the API contract. When a backend
endpoint changes, the matching frontend endpoint wrapper and types must be
created or updated.

## System Skills

The `.system` directory contains skills for managing skills themselves.

| Skill | Purpose |
| --- | --- |
| `.system/skill-creator/` | Defines the anatomy of a good skill, how to write concise trigger metadata, how to use progressive disclosure, and how to generate `agents/openai.yaml`. |
| `.system/skill-installer/` | Installs curated or GitHub-hosted skills into `$CODEX_HOME/skills` using helper scripts. |

Use `skill-creator` when creating or updating skills. Use `skill-installer` when
listing or installing skills from OpenAI's curated skills repository or another
GitHub path.

## Custom Skill: ui-ux-pro-max

`ui-ux-pro-max` is a custom UI/UX intelligence skill with searchable CSV data and
Python helper scripts.

Key files:

- `SKILL.md`: Required workflow for UI/UX design work.
- `scripts/search.py`: Command-line entry point.
- `scripts/core.py`: BM25 search and domain detection.
- `scripts/design_system.py`: Design-system generation and persistence.
- `data/*.csv`: Product, style, color, typography, UX, chart, icon, web, and
  React performance knowledge.
- `data/stacks/*.csv`: Stack-specific guidance for HTML/Tailwind, React,
  Next.js, Astro, Vue, Nuxt, Svelte, SwiftUI, React Native, Flutter, shadcn,
  Jetpack Compose, and related stacks.

The expected UI/UX workflow is:

1. Analyze product type, industry, style keywords, and stack.
2. Run a design-system search first:

   ```bash
   python3 .agent/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system -p "Project Name"
   ```

3. Optionally persist a master design system and page overrides:

   ```bash
   python3 .agent/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name" --page "dashboard"
   ```

4. Use targeted domain searches when extra detail is needed:

   ```bash
   python3 .agent/skills/ui-ux-pro-max/scripts/search.py "accessibility animation" --domain ux
   ```

5. Use stack searches for implementation-specific guidance:

   ```bash
   python3 .agent/skills/ui-ux-pro-max/scripts/search.py "responsive layout forms" --stack html-tailwind
   ```

Generated `__pycache__` files may appear under `scripts/`; they are runtime
artifacts, not source documentation.

## Skill Resource Types

Common resource types in this repository:

- `SKILL.md`: Core trigger metadata and workflow.
- `agents/openai.yaml`: UI metadata for agent skill lists and chips.
- `references/*.md`: Detailed guidance loaded only when relevant.
- `scripts/*`: Deterministic helper scripts for scaffolding, validation,
  analysis, extraction, or search.
- `assets/*`: Images, icons, templates, and static resources used by a skill.
- `data/*.csv`: Structured knowledge used by a skill script.
- `themes/*.md`: Theme definitions used by `theme-factory`.
- `LICENSE.txt`: Skill-specific license terms where included.

## Agent Workflow

When an agent works in a project that uses these skills, it should:

1. Read `.agent/skills/.curated/index.md`.
2. Load only the specific skill files relevant to the task.
3. State intended file changes before editing.
4. Keep changes inside the architecture defined by the skills.
5. Reuse existing backend, frontend, design-system, and API patterns.
6. Update backend and frontend contract files together when endpoints change.
7. Run or recommend the relevant checks.
8. Finish with the applicable Definition of Done checklist.

## Maintenance Rules

When adding or updating a skill:

- Use a folder name that matches the skill name.
- Keep `SKILL.md` concise and focused on agent behavior.
- Put detailed variants in `references/` instead of bloating `SKILL.md`.
- Put repeatable or fragile operations in `scripts/`.
- Put reusable output resources in `assets/`.
- Add or update `agents/openai.yaml` when UI metadata is needed.
- Do not add unrelated READMEs or process notes inside individual skill folders.
- Update this root README when the skill tree changes meaningfully.

`skills-lock.json` records installed external skill sources and hashes. The
current lock tracks `vercel-react-best-practices` from `vercel-labs/agent-skills`.
