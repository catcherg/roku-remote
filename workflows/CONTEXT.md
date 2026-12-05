# Repeatable Workflows (`workflows/`)

Numbered ICM stage pipelines for repeatable, multi-step work with human-editable handoffs between stages.

## Available Pipelines

| Workflow | Go To | Use When |
|----------|-------|----------|
| Build a feature or roadmap phase | `feature-phase/CONTEXT.md` | Planning, building, verifying, and closing out a roadmap phase, a hardening pass, or a backlog feature |
| Ship a release | `app-release/CONTEXT.md` | Taking a build through preflight, store assets, upload, and App Review |

## Triggers

| Keyword | Action |
|---------|--------|
| `status` | Scan every `workflows/*/stages/*/output/` folder and print ASCII pipeline progress per slug: a stage is COMPLETE for a slug when its folder holds that slug's `[slug]-*.md`, PENDING otherwise. Ignore `.gitkeep`, `.DS_Store`, and files that are not markdown |

## Stage Handoff Rules

- Each stage writes its markdown artifact to its own `output/` folder (`[slug]-[artifact].md`).
- A slug is lowercase kebab-case and stays the same through all four stages: `v<version>` for a release (`v1.0.0`), the plan's file name without `.md` for a feature or phase.
- Inspect or edit any file in `output/` before starting the next stage; the next stage reads whatever you leave there.
- Start a fresh agent session per stage whenever context grows large.
- Stage `output/*` files are git-ignored working artifacts (only `.gitkeep` is committed). Permanent artifacts live in `docs/plans/`, the release documents at the repo root, and source folders.
- Steps that need hardware, App Store Connect, or the Apple Developer portal are human steps: the stage prepares everything and waits at its checkpoint.
