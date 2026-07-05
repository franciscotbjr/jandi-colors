# 008 — Stateful Spec sync (upstream `main`)

- **Type:** chore
- **Status:** done
- **Created:** 2026-07-05
- **Completed:** 2026-07-05

## Description

Ran the upstream `update-project` wizard (`prompts/initialization/update-project.md`) to bring the
project's Stateful Spec install up to the **current GitHub version** (`franciscotbjr/stateful-spec`,
branch `main`, CHANGELOG `[Unreleased]` / upstream iteration 022). The install was on a lean,
older schema that predated several eras of the methodology.

- **Source:** `https://github.com/franciscotbjr/stateful-spec` @ `main` (raw fetch)
- **Scope:** full sync
- **Project Type:** software (set explicitly; was absent — defaulted to software)
- **Excluded:** the upstream **persona** files (`persona.md` / `persona-reference.md`) — upstream ships
  those to itself only, never downstream.

## Acceptance Criteria

- [x] `.stateful-spec/methodology/` refreshed from upstream (8 updated + 5 new files)
- [x] `Project Type: software` recorded in `project-definition.md`
- [x] Empty intake + backlog scaffolding created (never populated)
- [x] Operation prompts vendored to `prompts/operations/` and mirrored to all three tool ports
- [x] Root `AGENTS.md` rebuilt from the upstream template (rules 7–9, dangling reference fixed)
- [x] `Engramas` section added to `memory.md` (001–007 backfilled)
- [x] Preserved: `memory.md` custom content, `project-definition.md` custom sections, `history/001–007`

## Implementation Tasks

- [x] `methodology/`: updated `overview`, `roles`, `decision-framework`, `phases/01–05`; added
      `project-types`, `backlog`, `history-archiving`, `qa-phase`, `multi-agent-flow`
- [x] `project-definition.md`: added `Project Type: software` + `Category` to Project Identity
- [x] Scaffolded `.stateful-spec/intake/{Backlog,Discovery,QA}/` (+ READMEs) and `.stateful-spec/backlog.md`
- [x] Vendored `prompts/operations/` (12 software ops incl. `start-multi-agent-flow`)
- [x] Synced `.claude/commands/`, `.opencode/commands/`, `.antigravity/workflows/` (12 each);
      updated `.antigravity/rules.md` op list
- [x] Rebuilt root `AGENTS.md`; added `Engramas` section to `memory.md`

## Decisions

| # | Decision | Rationale |
|---|----------|-----------|
| D-1 | Full sync to upstream `main` (not a tagged release) | Upstream has no tags; `[Unreleased]` on `main` is the current version the developer asked for |
| D-2 | Adopt upstream's unified port format (frontmatter + bare op-name references, invoked as `/name`) | Upstream dropped the legacy `/project:` prefix; keeping ports byte-identical to source avoids drift |
| D-3 | Vendor `prompts/operations/` as the canonical source | Makes `AGENTS.md`'s "Source prompts live in `prompts/operations/`" reference resolve (was dangling) |
| D-4 | Exclude persona files; do not add `.cursor`; do not vendor `packages/` flow tooling | Persona is upstream-self-only; jandi uses Claude/OpenCode/Antigravity (no Cursor); flow tooling is optional |
| D-5 | Skip a root `CHANGELOG.md` entry | jandi does not maintain a root CHANGELOG; the wizard treats it as optional |

## Session Log

| Timestamp | Operation | Summary |
|-----------|-----------|---------|
| 2026-07-05 | analyze | Inventoried the lean older-schema install; diffed against upstream `main` (predates Project Type, Engramas, intake/backlog, archiving, QA-phase, multi-agent-flow, rules 7–9) |
| 2026-07-05 | plan | Chose full sync on branch `chore/stateful-spec-sync`; Project Type software; exclude persona |
| 2026-07-05 | implement | Refreshed methodology (13 files), set Project Type, scaffolded intake/backlog, vendored prompts, synced 3 ports, rebuilt AGENTS.md, added Engramas |
| 2026-07-05 | verify | Checked link resolution, op parity (12/12/12), memory coherence, and that package builds are unaffected (doc-only change) |
