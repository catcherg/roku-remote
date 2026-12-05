# Stage 04: Submit and Closeout (`04-submit-and-closeout`)

Support the submission and launch steps the owner performs, then bring the repo's records in line with what happened.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Earlier handoffs | `../01-preflight/output/`, `../02-store-assets/output/`, `../03-build-and-upload/output/` | Full files | What was decided, prepared, and tested |
| Release steps | `../../../../APP_STORE_CHECKLIST.md` | Sections 10 and 11 | Submission, rejection handling, launch |
| Rejection playbook | `../../../../ROKU_REMOTE_PROJECT_ROADMAP.md` | §3 Phase 6, task 5 | First responses to common rejections |
| Working agreement | `../../../../docs/references/non-negotiables.md` | Working Agreement | Mandatory closeout steps (its "After every task" list) |
| Git conventions | `../../../../docs/references/commands-and-tooling.md` | Git and Tags | Tag patterns |
| Website router | `../../../../website/CONTEXT.md` | Full file (only for the launch changes) | Website process and audit |

## Process

1. Give the owner the submission steps from checklist section 10 with the review notes and attachments ready.
2. If App Review rejects the build, draft the reply or the fix from the playbook and the checklist; the owner sends it.
3. After approval, prepare the website launch changes that checklist section 11 lists, following the website router, and propose the release tag.
4. Tick the checklist boxes the owner confirms, and update `docs/references/status.md` ("Current Snapshot", "Open Blockers", "Phase History").
5. Create the release tag only when the owner asks.
6. Save `output/[release-slug]-closeout.md` and make a Conventional Commit.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 1 | Submission steps, review notes, and attachments | Submit for review and report the outcome |
| 3 | Website launch changes and the proposed tag | Approve the launch changes and the tag |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Records match reality | Checklist boxes and `status.md` reflect only what the owner confirmed |
| Launch copy | Website launch changes follow `WEBSITE.md` and keep its pricing copy rules |
| Clean output folders | No `workflows/*/stages/*/output/*` file staged for commit |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Release closeout | `output/[release-slug]-closeout.md` | Submission outcome, launch changes, tag, remaining follow-ups |
