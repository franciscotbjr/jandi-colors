# Jandi Colors — AI Agent Instructions

This project uses the **Stateful Spec** methodology for AI-assisted development.

- **Project Type:** software — determines which conventions, templates, and operations apply (`software` is the default). See [`.stateful-spec/methodology/project-types.md`](.stateful-spec/methodology/project-types.md).

## Getting Started

1. **Read `.stateful-spec/memory.md`** — your entry point for current project state
2. **Read `.stateful-spec/project-definition.md`** — technology stack, conventions, quality gates
3. **Read `.stateful-spec/methodology/`** — the full methodology (phases, roles, decision framework)

To **refresh** methodology, prompts, or agent rules from upstream in an already configured repo, use the `update-project` initialization wizard from the Stateful Spec repository (`prompts/initialization/update-project.md` at <https://github.com/franciscotbjr/stateful-spec>).

## Methodology

Follow the 5-phase iteration cycle: **Analyze → Plan → Specify → Implement → Verify**

- Phase guides: `.stateful-spec/methodology/phases/`
- Roles and boundaries: `.stateful-spec/methodology/roles.md`
- Decision framework: `.stateful-spec/methodology/decision-framework.md`
- Supporting structures (all types): intake + backlog (`.stateful-spec/methodology/backlog.md`), history archiving (`.stateful-spec/methodology/history-archiving.md`), post-delivery QA (`.stateful-spec/methodology/qa-phase.md`)
- Optional multi-agent flow (software): `.stateful-spec/methodology/multi-agent-flow.md`

## Operation Prompts

The following operations are available as native commands or workflows:

- **Claude Code:** invoke with `/name` (commands in `.claude/commands/`)
- **OpenCode:** invoke with `/name` (commands in `.opencode/commands/`)
- **Antigravity:** reference the workflow by name to invoke it (workflows in `.antigravity/workflows/`)

This table lists the operations for this project's Project Type (**software**). All types share the lifecycle, review, documentation, and commit-message ops; the software type adds the spec / test / debug / refactor / flow ops. See [`.stateful-spec/methodology/project-types.md`](.stateful-spec/methodology/project-types.md).

| Operation | Purpose |
|-----------|---------|
| `start-session` | Start a new session — creates iteration file and marks it as open |
| `end-session` | End the current session — summarizes work and closes the iteration |
| `resume-session` | Resume work — loads project context and picks up where you left off |
| `save-session` | Save session progress — updates memory.md and iteration files |
| `create-technical-spec` | Write a technical specification for new work |
| `write-tests` | Generate tests for existing or new code |
| `debug-issue` | Diagnose and fix a bug with structured root cause analysis |
| `refactor-code` | Safely restructure code without changing behavior |
| `start-multi-agent-flow` | Optional: two-agent autonomous milestone loop (PM + Engineer) — see `.stateful-spec/methodology/multi-agent-flow.md` |
| `review-changes` | Self-review changes before committing |
| `write-commit-message` | Generate a well-structured commit message |
| `update-documentation` | Update docs after implementing a change |

Source prompts live in `prompts/operations/`. The tool-specific files (`.claude/commands/`, `.opencode/commands/`, `.antigravity/workflows/`) mirror these sources.

## Rules for All Work

1. All content must follow the conventions in the Project Definition
2. All quality gates must pass before work is considered complete
3. Do not introduce patterns or structures not in the Project Definition without discussing first
4. When modifying existing content, minimize the diff — prefer targeted changes over rewrites
5. Make small, logical commits that leave the repository in a working state
6. Track iterations in `.stateful-spec/history/` and keep `.stateful-spec/memory.md` current
7. **Engramas maintenance** — After any lifecycle operation that modifies a history file (`start-session`, `save-session`, `end-session`), update the **Engramas** section in `.stateful-spec/memory.md` using the map-reduce compaction algorithm: (a) group Session Log entries in batches of 5 and summarize each batch into 1-2 lines; (b) combine the Description, batch summaries, Decisions Made, and Blockers & Notes into three engram fields — `Summary` (1-2 sentences), `Key Decisions` (up to 3 bullets), `Learnings` (up to 3 bullets). **Two-tier compaction:** the Engramas table is bounded — recent N iterations (default 10) have individual rows; older iterations fold into a single `0-archived` Archive row. When the active row count exceeds N, merge the oldest active row into the Archive row — first **appending that row's full content verbatim to `.stateful-spec/history/.archived/memory.md`** so the fold loses no detail. Keep the Engramas table in sync with the History Index.
8. **Intake & backlog** — Keep raw inbound work in `.stateful-spec/intake/{Backlog,Discovery,QA}/` behind a READY gate, and triaged opportunities in `.stateful-spec/backlog.md` (`O-NNN`, sequential / stable / never reused). Triage `ready` items at session kickoff and close. A defect against the current spec reopens the milestone — it is not a backlog opportunity. See `.stateful-spec/methodology/backlog.md`.
9. **History archiving** — Keep `.stateful-spec/history/` bounded: older iterations move to `.stateful-spec/history/.archived/` (resolvable from the History Index, never bulk-read); computing the next `NNN` scans **both** `history/` and `history/.archived/`. The cold-store ledger `history/.archived/memory.md` is written by the Engrama fold (rule 7, threshold `N`), which runs **independently** of the central-file `git mv` (threshold `RAW_HISTORY`) — so it legitimately lags file-archiving by up to `N − RAW_HISTORY` iterations. See `.stateful-spec/methodology/history-archiving.md`.

### Iteration tracking

For every **non-trivial** work unit (feature, bugfix, refactor, methodology or documentation change driven by a plan or spec), **before** substantive implementation:

- Create `.stateful-spec/history/NNN-[kebab-name].md`, where `NNN` is the next number after existing files across **both** `history/` and `history/.archived/`.
- Update **Active Work** and **History Index** in `.stateful-spec/memory.md` when starting; move completed work to **Recent Completions** when done, and keep the **Engramas** table in sync (rule 7).

**Trivial** edits may skip a new iteration file (e.g. typo fix, obvious one-line correction with no acceptance criteria). When in doubt, create an iteration file — it keeps audits straightforward.

If the session **starts with a direct task** (e.g. "implement this plan") instead of a full session-resume dialog, still create or attach to an iteration file **before** implementing.

### Session lifecycle

Use `start-session` at the beginning of an implementation cycle to create an iteration file and mark it as the **Open Session** in `memory.md`:
- **Claude Code:** `/start-session`
- **OpenCode:** `/start-session`
- **Antigravity:** `start-session` workflow

While a session is open, every operation prompt (spec writing, code review, documentation, debugging, etc.) registers its contributions to the Session Log of the open iteration file. Use `end-session` to summarize all work, close the iteration, and clear the Open Session flag (use the corresponding syntax above).

If an agent instance detects an Open Session in `memory.md`, it should maintain that session — appending entries and not creating competing iterations. If asked to start a new session while one is open, the agent must ask for approval to close the existing one first.

The session boundaries also run the **intake triage** (kickoff and close) and the idempotent **history-archiving** operation. When a delivered artifact later fails human / real-world testing, the **post-delivery QA** loop (`.stateful-spec/methodology/qa-phase.md`) registers, routes, and turns each defect into a lesson; process failures *during* a multi-agent flow are logged as `[INCIDENT]` entries in the Session Log and swept into Engrama learnings at close.
