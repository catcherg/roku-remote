# ICM Conventions for Clicker

This repository applies the Interpretable Context Methodology (ICM) to keep coding-agent context small, modular, and auditable.

## Five-Layer Hierarchy

Agents read down the layers and stop as soon as they have what they need:

```text
Layer 0: CLAUDE.md                 "Where am I?"            Always loaded (<80 lines)
Layer 1: CONTEXT.md                "Where do I go?"         Read on entry (<80 lines)
Layer 2: Area or Stage CONTEXT.md  "What do I do?"          Read per task (<80 lines)
Layer 3: docs/references/*.md      "What rules apply?"      Loaded selectively (<200 lines)
Layer 4: outputs, plans, code      "What am I working on?"  Per-task artifacts
```

- **Layer 3 is the factory:** stable rules, conventions, and design constraints.
- **Layer 4 is the product:** per-run plans, stage outputs, and diffs.

## Core Rules

1. **`CONTEXT.md` is routing, not content:** Every `CONTEXT.md` answers three questions: what this folder is, what to load, and what the process is. Never paste full rules or long examples into a `CONTEXT.md`.
2. **Selective section routing:** Every Inputs table names the exact section of a file to read (or "Full file" only when truly needed). Never auto-import `ROKU_REMOTE_PROJECT_ROADMAP.md` or other large docs into `CLAUDE.md`.
3. **Canonical sources:** Every rule lives in ONE file. Other files link to it. If a rule appears in two places, turn one into a pointer.
4. **One-way references:** Downstream layers point to upstream layers (stages -> references -> code and spec docs). Reference files never point back to stages or `CONTEXT.md` routers.
5. **Stage contracts:** Every workflow stage `CONTEXT.md` uses the standard shape: `Inputs`, `Process`, `Checkpoints` (for stages that need a human decision), `Audit` (pass/fail table), and `Outputs`.
6. **Stage handoffs via `output/`:** Workflow stages write plain-text markdown to `output/`. A verify stage may also save screenshots there as evidence. Humans can inspect and edit any output file before the next stage runs.
7. **Specs are contracts:** Planning stages define WHAT and WHEN (behavior, invariants, UX states), never HOW (exact view code or line-by-line changes).
8. **Docs over outputs:** Agents learn coding and UI patterns from canonical reference docs (`docs/references/`, the roadmap, `WEBSITE.md`), not by copying older files or past stage outputs.

## Canonical Spec Documents

These files predate the ICM layout and stay where they are. Routers point into them by section; nothing copies them.

| Document | Canonical For |
|----------|---------------|
| `ROKU_REMOTE_PROJECT_ROADMAP.md` | ECP protocol, discovery strategy, Local Network privacy, Limited mode, trademark rules, phase tasks and Definitions of Done (limits: `docs/references/spec-drift.md` section "Precedence") |
| `WEBSITE.md` | Website product, design, and implementation decisions |
| `APP_STORE_CHECKLIST.md` | Release steps and their live checkbox state |
| `APP_STORE_LISTING.md` | Store listing text, review notes, and screenshot captions |

## Trigger Keywords

- **`status`**: Read `docs/references/status.md` ("Current Snapshot") and scan all `workflows/*/stages/*/output/` folders to render pipeline completion status.
- **`audit-context`**: Verify all ICM guardrails below across the repository and report any violations.

## Quality Guardrails

- Root `CLAUDE.md` and every `CONTEXT.md`: **under 80 lines**.
- Every file in `docs/references/`: **under 200 lines** (split if larger).
- No `@ROKU_REMOTE_PROJECT_ROADMAP.md` or bulk `@file` imports in `CLAUDE.md`.
- Every relative path named in a `CLAUDE.md` or `CONTEXT.md` resolves to a real file or folder, from the file's own folder or from the repo root. A bare reference file name (`purchases.md`) means `docs/references/<name>`.
- Every section named in an Inputs table exists as a heading in the target file.
- Every persistent empty folder (such as `output/`) contains a `.gitkeep` file.
- No Unicode em dashes in ICM context or reference files.
- Do not commit ephemeral `workflows/*/stages/*/output/*` run artifacts unless intentionally archiving a run.
