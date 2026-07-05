# Jandi Colors — Project Memory

> Stateful Spec entry point. Read this first when resuming work.

## Project

**Name:** Jandi Colors
**Package:** `@jandi/colors`
**Description:** Color palette of 8 design tokens derived from the blue pigment of jenipapo (Genipa americana), distributed as multi-format tokens (CSS, SCSS JSON W3C, Tailwind, Swift, Kotlin, Rust).

## Status

**Active development** — v0.1.0 (TypeScript npm + Rust crate)

## Open Session

*(none)*

## Active Work

*(none)*

## Recent Completions

- [x] Stateful Spec onboarding and initial setup → `history/001-stateful-spec-onboarding.md` (2026-05-09)
- [x] Publicar @jandi/colors como pacote TypeScript npm → `history/002-npm-typescript-package.md` (2026-05-09)
- [x] Publicar jandi-colors como crate Rust (crates.io) → `history/003-rust-cratesio-package.md` (2026-05-10)
- [x] Security audit remediation — TypeScript (npm) → `history/004-security-audit-remediation.md` (2026-05-11)
- [x] Security audit remediation — Rust crate (crates.io) → `history/005-rust-security-audit.md` (2026-05-11)
- [x] Adicionar referência Rust ao README.md raiz + correções nos READMEs internos → `history/006-readme-rust-reference.md` (2026-05-11)
- [x] Fix npm build cache (GitHub Actions) → `history/007-fix-npm-build-cache.md` (2026-06-12)
- [x] Stateful Spec sync to upstream `main` → `history/008-stateful-spec-sync.md` (2026-07-05)

## Key Decisions

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-05-09 | Use Stateful Spec methodology | Improve AI-assisted development continuity |
| 2026-05-09 | Monorepo sem workspaces | `packages/typescript/` independente evita acoplamento |
| 2026-05-09 | Bundler tsup | Zero-config, ESM+CJS+.d.ts em um comando |
| 2026-05-09 | Assets estaticos duplicados + testes | Legibilidade direta, teste anti-drift |
| 2026-05-09 | source-of-truth.json dedicado | Consumivel por qualser linguagem |
| 2026-05-09 | RGB/HSL hardcoded + validacao matematica | Precisao garantida por teste |
| 2026-05-09 | CI automatizado com GitHub Actions | Pipeline completo com test + build + publish em tags |
| 2026-05-09 | ESLint + Prettier (strict) | Familiar, plugins maduros |
| 2026-07-05 | Sync Stateful Spec to upstream `main` (full sync) | Adopt Project Type, Engramas, intake+backlog, history-archiving, QA-phase; fix stale/dangling AGENTS.md refs (it. 008) |

## Constraints & Reminders

- **Hex values must never change:** `#C8D5CC`, `#8FA7B3`, `#5D7F96`, `#3D5F80`, `#2C4A6E`, `#1E3452`, `#11203A`, `#0A1424`
- **Cultural names must not be altered** (Suco verde, Brisa, Oby, Jandi, Genipina, Nhandi, Yandi, Tinta de guerra)
- **Dual ESM/CJS package** via tsup
- **No runtime dependencies** — devDependencies only (tsup, vitest, typescript, eslint, prettier)
- **Scope `@jandi` deve ser criado manualmente no npmjs.com antes do primeiro publish**
- **NPM_TOKEN** deve ser adicionado como secret no repo
- **Rust crate:** `packages/rust/` — `#![no_std]`, feature flags for frameworks/serde/contrast
- **CARGO_REGISTRY_TOKEN** deve ser adicionado como secret no repo para publish do crate

## History Index

| # | Name | Status | Date |
|---|------|--------|------|
| 001 | Stateful Spec onboarding | done | 2026-05-09 |
| 002 | Publicar @jandi/colors como pacote TypeScript npm | done | 2026-05-09 |
| 003 | Publicar jandi-colors como crate Rust (crates.io) | done | 2026-05-10 |
| 004 | Security audit remediation — TypeScript (npm) | done | 2026-05-11 |
| 005 | Security audit remediation — Rust crate | done | 2026-05-11 |
| 006 | Adicionar referência Rust ao README.md raiz | done | 2026-05-11 |
| 007 | Fix npm build cache (GitHub Actions) | done | 2026-06-12 |
| 008 | Stateful Spec sync to upstream `main` | done | 2026-07-05 |

## Engramas

> Compiled memory from history. The agent reads this section for context without
> loading all `history/` files. Each row links to the History Index via `#`.
> If the engram is insufficient, consult the corresponding history file.
>
> **Two-tier compaction:** The table holds at most `N` active rows (default 10)
> plus one Archive row. When the active row count exceeds N, the oldest row merges
> into the Archive row at the bottom — first appending that row's full content
> verbatim to `history/.archived/memory.md` so the fold loses no detail (see
> `methodology/history-archiving.md`).

<!-- N = 10 -->

| # | Summary | Key Decisions | Learnings |
|---|---------|---------------|------------|
| 008 | Synced Stateful Spec to upstream `main` (full sync): refreshed methodology, set Project Type software, added Engramas + intake/backlog, rebuilt AGENTS.md, synced ports. | Adopt upstream unified port format (`/name`); vendor `prompts/operations/` as canonical source; exclude persona / Cursor / flow tooling | A lean older-schema install can be brought current without touching product code — the sync is doc-only |
| 007 | Fixed the npm build cache in the GitHub Actions workflow so CI builds succeed. | — | CI cache config must match the package's lockfile path |
| 006 | Added a Rust usage reference to the root README and corrected the internal package READMEs. | — | — |
| 005 | Remediated the security audit findings for the Rust crate (crates.io). | Rust crate is `#![no_std]` with feature flags (frameworks / serde / contrast) | — |
| 004 | Remediated the security audit findings for the TypeScript npm package. | No runtime dependencies — devDependencies only (tsup, vitest, typescript, eslint, prettier) | — |
| 003 | Published jandi-colors as a Rust crate to crates.io. | Publish targets are npm + cargo; `CARGO_REGISTRY_TOKEN` kept as a repo secret | — |
| 002 | Published `@jandi/colors` as a TypeScript npm package (dual ESM/CJS via tsup). | tsup bundler (ESM+CJS+.d.ts in one command); `@jandi` scope created manually; `NPM_TOKEN` as a repo secret | — |
| 001 | Onboarded the project onto Stateful Spec and set up the initial multi-format token structure. | Adopt Stateful Spec; monorepo without workspaces; RGB/HSL hardcoded + math validation; ESLint+Prettier strict; GitHub Actions CI | Duplicated static assets + anti-drift tests keep the 8 hex values consistent across formats |
| 0-archived | _(no iterations archived yet)_ | — | — |

## Project Structure (after v0.1.0)

```
jandi-colors/
├── packages/typescript/     # @jandi/colors npm package
│   ├── src/               # TypeScript source
│   ├── css/               # CSS custom properties
│   ├── scss/             # SCSS variables + mixins
│   ├── json/              # W3C Design Tokens
│   ├── tailwind/           # Tailwind config
│   └── tests/             # vitest tests
├── packages/rust/          # jandi-colors (crates.io)
├── tokens/                # Ecosystems without package manager
│   ├── swift/
│   └── kotlin/
└── docs/
```