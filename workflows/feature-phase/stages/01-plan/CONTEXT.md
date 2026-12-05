# Stage 01: Plan (`01-plan`)

Produce a short, reviewable plan (`docs/plans/<slug>.md`) that states the scope, the slices of work in order, the tests, the open questions, and the human steps before any code is written.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Hard rules | `../../../../docs/references/non-negotiables.md` | Non-Negotiables, Working Agreement | Scope limits and what needs the owner's approval |
| Live status | `../../../../docs/references/status.md` | Current Snapshot, Open Blockers | What is done, blocked, or undecided |
| Spec | `../../../../ROKU_REMOTE_PROJECT_ROADMAP.md` | §3 (target phase) plus the §1 and §2 sections it cites | Tasks and Definition of Done |
| Stale spec text | `../../../../docs/references/spec-drift.md` | Precedence, Roadmap | Roadmap text that later decisions replaced |
| Architecture | `../../../../docs/references/architecture.md` | Data Paths, Superseding Decisions | How the pieces connect today |

## Process

1. Read the target phase or feature in the roadmap and check `spec-drift.md` for anything in it that no longer holds.
2. Check `status.md` for blockers and for work that is already done, and search the code and the site for the target behavior so the plan starts from what exists.
3. Break the work into small, ordered slices (RokuKit before app UI where both change).
4. For each slice, state the behavior and the tests (WHAT and WHEN), the areas touched, open questions with a recommended default, and human steps (hardware, App Store Connect, Apple Developer portal).
5. Write the plan to `docs/plans/<slug>.md` and a brief handoff to `output/`.
6. Pause at Checkpoint 1 until the human approves the plan and answers the open questions.
7. Record the approved slice order and the owner's answers in `docs/plans/<slug>.md` and in `output/[slug]-plan.md`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 5 | Slice breakdown, open questions with defaults, and human steps | Approve the plan, override defaults, or change the order before Stage 02 |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Scope | Nothing that adds a server, an account system, or a non-Roku brand |
| Specs are contracts | The plan says WHAT and WHEN; no view code or line-by-line changes |
| Tests named | Every RokuKit slice names the unit tests it adds |
| Stale text | No slice relies on roadmap text that `spec-drift.md` lists as replaced |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Plan | `../../../../docs/plans/<slug>.md` | Markdown plan |
| Stage handoff | `output/[slug]-plan.md` | Approved slice order and answers to open questions |
