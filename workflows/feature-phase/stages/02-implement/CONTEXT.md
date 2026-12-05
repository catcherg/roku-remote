# Stage 02: Implement (`02-implement`)

Carry out the approved plan slice by slice, loading only the area `CONTEXT.md` needed for the active slice.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 01 handoff | `../01-plan/output/[slug]-plan.md` | Full file | Approved order and resolved questions |
| Plan | `../../../../docs/plans/<slug>.md` | Active slice only | Behavior and tests for this slice |
| Area router | `../../../../RokuKit/CONTEXT.md`, `../../../../App/CONTEXT.md`, `../../../../website/CONTEXT.md`, or `../../../../AppStore/CONTEXT.md` | Active area only | Focused rules and Layer 3 references |

## Process

1. Load only the active slice of the plan and the matching area `CONTEXT.md`.
2. For RokuKit changes, write the failing unit test first.
3. Implement the slice strictly within scope; if a non-negotiable or a superseding decision would have to change, stop and ask the owner.
4. Run the checks the area `CONTEXT.md` names.
5. Run the Audit table below and record changed files, tests added, and any deviations in `output/[slug]-impl.md`.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Non-negotiables | Every rule in `non-negotiables.md` still holds (networking in RokuKit, TV-only controls, brand, no backend) |
| Minimal scope | Changes match the active slice; no unrelated refactors |
| Docs over outputs | Code follows `docs/references/` and the spec documents, not older stage outputs |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Implementation handoff | `output/[slug]-impl.md` | Changed files, tests added, deviations, human steps still owed |
