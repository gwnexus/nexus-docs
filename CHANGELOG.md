# Changelog

All changes to the **nexus-docs site** itself (content, structure, navigation, build). Changes to the Nexus platform are documented on the [/changelog](/src/app/changelog/page.mdx) page.

---

## 2026-12-25

- Secret scan: `.gitleaks.toml` loads the built-in rules again and adds one for Nexus tokens; the pre-commit hook redacts findings; new workflow `secret-scan` scans the full history on every push and pull request
- `cli`: version notes for nexus-cli 0.42.1 to 0.55.0, new section "Code signals", `nexus push --force`, `nexus code-report`, `--skip-claude-check`; `changelog`: nexus-cli v0.42.1 - v0.55.0
- `claude-code/browser-tool`, `platform-settings`: Claude in Chrome is no longer offered since NEXUS-APP 0.22.0, project default, feature flag `browser_tools`; `feature-flags`: row for the flag
- NEXUS-APP 0.22.1: `env-setup` (project setting `policy.env_secrets` is available, the nexus-cli part is not released); `project-settings`: row for the setting; `changelog`: v0.22.1; `roadmap`: patch release line

## 2026-12-24 (with the NEXUS-APP 0.22.0 docs)

- New page `invitations` (ADR-0174 to ADR-0176): sending, accepting, welcome wizard, limits, troubleshooting
- New page `work-hierarchy` (ADR-0180): epics, release lines, typed links, task categories, test plans and runs, MCP tools, errors
- `project-wizard`: Quick Setup in three steps, Advanced setup (formerly Full Setup), create behaviour, safe edits, archive and duplicate, project areas
- `platform-settings`: Manage access (ADR-0177); `source-control`: PR review bot (ADR-0181); `project-settings`: personal address on by default; `security`: user search, checks and secrets in 0.22.0
- `mcp-server`, `mcp-tools`: nexus-mcp 0.15.0, 72 tools; `api`: response changes in 0.22; `cli`: upgrade note for nexus-cli 0.55.0; `dispatch`, `skills`: epics and `/nexus-test-plan`
- `changelog`: v0.22.0 and v0.21.7; `roadmap`: v0.22.0 released, multi-tenant and cost items moved to v0.23.0; homepage banner for v0.22
- New page `env-setup` (ADR-0185, ADR-0187): encrypted env files with SOPS, age and a YubiKey as an opt-in, plain `.env` files stay the default; first setup, everyday tasks, recipients, key loss and recovery, migration, check findings, agents and safety; navigation entry and a link from `cli`
- `cli`: env file layers; `.env.nexus.local` holds the nexus layer only (no "project secrets" wording), rules for `ANTHROPIC_*` per project type, variables never injected from env files, incubator section

## 2026-12-17

- NEXUS-APP 0.21.0: `adrs` (review decisions, change requests, review history, overview, `adr_decide` decisions); new `notifications` page and navigation entry; `textract` (extraction badge, re-run and re-embed, processing banner); `confidentiality` (effective level, fail closed, local endpoint keys); `knowledge-base` (Markdown download); `nexus-link` (model routing, local AI services); `actors` pages rewritten for Model Profiles; `mcp-server` and `dispatch` (Dispatch reply roles, named actor); `project-wizard` and `api` (Taskmaster preflight, OpenCode modes, new routes)
- `roadmap`: v0.22.0 with the moved multi-tenant and cost items, v0.21.0 released; `changelog`: v0.21.0; homepage banner for v0.21
- `ai-gateway`, `dispatch`, `dispatch/engines`: "later 0.20.x update" wording replaced, the Gateway and OpenCode delivery stay planned
- nexus-gateway 0.3.0 to 0.6.1: `ai-gateway` gets "Runtime behavior" (error codes `policy_stale`, `no_eligible_deployment`, `context_too_long`; reviewed data boundary and advertised surfaces for local models; output-token cap; `effective_profile`; `/health/ready` bundle readback and readiness alerting); link from `actors/model-routing`
- NEXUS-APP 0.21.0 follow-ups: `confidentiality` (customer classification floor); `languages` and `platform-settings` (date and time display, Languages & formats, browser tool); `actors/model-routing` (Model source and AI Setup); `nexus-link` (node short names, `models` heartbeat in nexus-link 0.21.0); `api` (response changes in 0.21); `security` (release database snapshots, tenant scoping 0.21.3 to 0.21.5); `mcp-server` (0.21.5 role rows); release date 2026-11-24 on `changelog` and `roadmap`
- `changelog`: v0.21.1 - v0.21.6; `roadmap`: patch releases line
- nexus-gateway 0.7.0 to 0.9.1: `ai-gateway` runtime behavior (classification source, `restricted` fallback, scheduled context check, probe journal, admission candidates, `policy_revision`)
- README: environment section
- New page `claude-code/browser-tool` (ADR-0158): browser tool choice in My Settings, one-time Playwright setup, guided login for protected sites and the session file as a credential, `.vault/screenshots` output and its devbox checks, shot lists, hub auto-login not covered; navigation entry and a link from `claude-code/workspace`

## 2026-11-14

- NEXUS-APP 0.20.0: `mcp-server` role matrix for task, document, session and Dispatch write tools; `confidentiality` gets "External AI processing" (Strictly Confidential, local embeddings and OCR), with notes in `textract` and `knowledge-base`; ADR governance and supersession close in `adrs`; `feature-flags` (`ai_hardware`, removed flags), `nexus-link`, `api` (customers, preflight, project roles), `architecture` (visible one-way links), `project-wizard` (Developer tools, comments), `dispatch/control` (one Dispatch card, simulator page), `skills` (skill updates), `plugins` (released versions)
- AI Gateway and OpenCode Automatic delivery marked as planned for a later 0.20.x update (`ai-gateway`, `dispatch`, `dispatch/engines`, `roadmap`, navigation); self-hosting planned after MVP validation in `roadmap`
- nexus-cli 0.39.8 to 0.42.0: notices without titles (`dispatch`, `dispatch/manager`), one manager per hub, `nexus reload`, `nexus man`, version notes and upgrade note in `cli`
- `changelog`: v0.20.0, v0.19.2, nexus-cli v0.39.8 to v0.42.0; homepage banner for v0.20

## 2026-11-11

- NEXUS-APP 0.19.1: `mcp-server` gets a "Permissions on write tools" section; role notes in `adrs`, `knowledge-base`, `cli` (import); AI Hardware access in `nexus-link`; one-way link visibility in `architecture`; `/api/system/version` in `api`; changelog v0.19.1
- nexus-cli 0.39.7: fenced Dispatch notices (`dispatch`, `dispatch/manager`), `RETIRED` scripts (`workspaces`), version notes and changelog up to 0.39.7, recommended version in `cli`, `dispatch/engines`, `roadmap`

## 2026-11-10

- New pages for NEXUS-APP 0.19.0: `dispatch/engines`, `dispatch/manager`, `dispatch/control`, `project-wizard`; navigation gets a Dispatch group and a Project Wizard entry
- `dispatch`: rewritten for the Automatic and Indirect engines, lifecycle table, sweep entry points, notices and the untrusted title, dashboard replies, authorship and event feed, inbox scopes
- `cli`: `nexus dispatch` commands, dispatches pane, `nexus run` flags, `nexus classification`, `nexus actors run|export`, version notes 0.31.3 to 0.39.6, upgrade note for 0.19.0
- `claude-code/workspace`, `claude-code/plugins`, `skills`, `project-settings`, `platform-settings`, `directives`, `actors`, `quickstart`: dispatches pane, nexus-core 1.3.3 to 1.5.2, mandatory skills, Dispatch skills, `policy.dispatch_automation`, Dispatch Automation and Dispatch Runners, automatic directive, wizard step numbers, Classic agent mode vs. Indirect engine
- `roadmap`, `changelog`: v0.19.0 and v0.18.4 released, v0.20.0 with OpenCode delivery, self-hosting at v0.21.0, nexus-cli 0.31.3 to 0.39.6, nexus-core 1.3.3 to 1.5.2; retired "vault letter" wording
- Homepage banner for v0.19
- `Heading`: default `level` in the parameter list instead of reassigning it, so `npm run lint` passes

## 2026-11-01

- NEXUS-APP 0.18.0 to 0.18.3, nexus-cli to 0.31.2: new `source-control` page; consent for executable content, workspace shadow, per-key fork sync, skill disable and export, directives page; embeddings and document text extraction opt-in per server

## 2026-07-14

- `mcp-server`: sync to nexus-mcp v0.10.3 — bump version ref, correct tool count to 62, Layer 1 to 6 tools, Layer 2 to 48 tools, add `project_update` entry, add Schema Version Envelope section
- `mcp-tools`: update stub tool count to 62
- `changelog`: add v0.10.3 entry; remove doc-site-internal artefacts (`Docs: Corrected Tool Count`) from changelog — doc-site changes belong here only
- `changelog`: remove Nexus Docs Site launch note from v0.9.1 — doc-site-internal
- `page` (homepage): update "New in" banner to v0.10.3
- `roadmap`: update tool version ref to nexus-mcp v0.10.3
- `cli`: add `nexus run` usage guide, offline mode (`--no-db`), `.nexus/env` vs `.env.nexus.local` table, Headroom troubleshooting section
- `quickstart`: add step 4 — Headroom / cost control setup
- `workspaces`: add "Files written by nexus pull" reference table
- `plugins`: expand nexus-headroom-intercept — observed compression ratios, verify transform mode, cache and retrieval docs; remove stale distribution/auto-assignment section

## 2026-06-27

- Initial Nexus documentation site — deployed to docs.nexus.gatewarden.eu
- MDX content for all routes: Getting Started, Tools, Core Concepts, Reference
- FlexSearch build-time index, dark mode, sidebar navigation with scroll-spy
- Built on tailwind-plus-protocol template (Tailwind Plus commercial license)
- Netlify deployment as separate site from nexus-hub (ADR-0001, ADR-0002)

---

## 2025-07-29

- Update to React 19 and Next.js 15.4

## 2025-04-28

- Update template to Tailwind CSS v4.1.4

## 2025-04-17

- Fix header opacity
- Organize imports
- Fix scrolling issues when navigating from the mobile nav ([#1387](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1387), [#1666](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1666))

## 2025-04-10

- Update template to Tailwind CSS v4.1.3

## 2025-03-22

- Update template to Tailwind CSS v4.0.15

## 2025-02-18

- Fix responsive design issue in footer

## 2025-02-10

- Update template to Tailwind CSS v4.0.6

## 2025-01-23

- Update template to Tailwind CSS v4.0

## 2024-11-01

- Fix code block rendering when no snippet language is specified ([#1643](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1643))

## 2024-08-08

- Configure experimental `outputFileTracingIncludes` for hosting on Vercel

## 2024-06-21

- Bump Headless UI dependency to v2.1
- Update to new data-attribute-based transition API

## 2024-06-18

- Update `prettier` and `prettier-plugin-tailwindcss` dependencies

## 2024-05-31

- Fix `npm audit` warnings

## 2024-05-07

- Bump Headless UI dependency to v2.0

## 2024-01-17

- Fix `sharp` dependency issues ([#1549](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1549))

## 2024-01-16

- Replace Twitter with X

## 2024-01-10

- Update Tailwind CSS, Next.js, Prettier, TypeScript, ESLint, and other dependencies
- Update Tailwind `darkMode` setting to new `selector` option
- Fix `not-prose` typography alignment issues
- Add name to MDX search function
- Sort classes

## 2023-10-03

- Add missing `@types/mdx` dependency ([#1512](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1512))

## 2023-09-07

- Added TypeScript version of template

## 2023-08-15

- Bump Next.js dependency

## 2023-07-31

- Port template to Next.js app router

## 2023-07-24

- Fix search rendering bug in Safari ([#1470](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1470))

## 2023-07-18

- Add 404 page
- Sort imports and other formatting

## 2023-05-16

- Bump Next.js dependency

## 2023-05-15

- Replace Algolia DocSearch with basic built-in search ([#1395](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1395))

## 2023-04-11

- Bump Next.js dependency

## 2023-03-29

- Bump Tailwind CSS and Prettier dependencies
- Sort classes

## 2023-03-22

- Bump Headless UI dependency

## 2023-02-15

- Fix scroll restoration bug ([#1387](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1387))

## 2023-02-02

- Bump Headless UI dependency

## 2023-01-16

- Fixes yarn compatibility ([#1403](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1403))
- Bump `zustand` dependency

## 2023-01-07

- Enable markdown table support in using `remark-gfm` plugin ([#1398](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1398))
- Fix SVG attribute casing ([#1402](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1402))

## 2023-01-03

- Fix header disappearing in Safari ([#1392](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1392))

## 2022-12-17

- Bump `mdx-annotations` dependency

## 2022-12-16

- Fix scroll jumping issue with Dialog in Safari ([#1387](https://github.com/tailwindlabs/tailwind-plus-issues/issues/1387))
- Update "API" item in header navigation link to home page
- Bump Headless UI dependency

## 2022-12-15

- Initial release
