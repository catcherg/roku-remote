# Stage 04: Closeout (`04-closeout`)

Complete the bookkeeping after a verified change and prepare the Conventional Commit and PR summary.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 and 03 handoffs | `../02-implement/output/`, `../03-verify/output/` | Full files | Changes, test counts, open human steps |
| Working agreement | `../../../../docs/references/non-negotiables.md` | Working Agreement | Mandatory closeout steps (its "After every task" list) |
| Live status | `../../../../docs/references/status.md` | Current Snapshot, Open Blockers | Status update target |
| Git conventions | `../../../../docs/references/commands-and-tooling.md` | Git and Tags | Commit style and tag patterns |

## Process

1. Tick the matching boxes in the roadmap Definition of Done or `APP_STORE_CHECKLIST.md`, only for items Stage 03 verified.
2. Update `docs/references/status.md` ("Current Snapshot", plus "Open Blockers", "Known Rough Edges", or "Phase History" if they changed).
3. If the change made an older document untrue, correct that document or add one line to `docs/references/spec-drift.md`.
4. If a new gotcha surfaced, add it to its ONE home in `docs/references/` (never into `CLAUDE.md` or a `CONTEXT.md`).
5. Run the `audit-context` guardrails and create a Conventional Commit.
6. Save the PR-ready summary to `output/[slug]-closeout.md`.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Bookkeeping synced | Checkboxes and `docs/references/status.md` match what was verified |
| Canonical docs clean | Root `CLAUDE.md` and every `CONTEXT.md` still under 80 lines; no rule duplicated |
| Clean output folders | No `workflows/*/stages/*/output/*` file staged for commit |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Closeout summary | `output/[slug]-closeout.md` | PR title, summary, test evidence, remaining human steps |
