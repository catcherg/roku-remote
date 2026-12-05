# Feature / Phase Pipeline (`workflows/feature-phase/`)

Four-stage ICM pipeline for planning, implementing, verifying, and closing out a roadmap phase or a multi-step feature.

## Task Routing

| Stage | Go To | Description |
|-------|-------|-------------|
| 01 Plan | `stages/01-plan/CONTEXT.md` | Draft `docs/plans/<slug>.md` and get human sign-off |
| 02 Implement | `stages/02-implement/CONTEXT.md` | Execute the approved plan slice by slice using the area routers |
| 03 Verify | `stages/03-verify/CONTEXT.md` | Run package, app, website, simulator, and hardware checks with evidence |
| 04 Closeout | `stages/04-closeout/CONTEXT.md` | Tick checkboxes, update `status.md`, commit |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Hard rules | `../../docs/references/non-negotiables.md` | Invariants, working agreement, scope limits |
| Live status | `../../docs/references/status.md` | Current phase, blockers, rough edges |
| Commands | `../../docs/references/commands-and-tooling.md` | Exact build, test, and tooling commands |
| Reference index | `../../docs/references/CONTEXT.md` | Selective roadmap section map |
