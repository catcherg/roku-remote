# Stage 01: Preflight (`01-preflight`)

Establish whether the code and the Apple-side setup are ready for a build to be uploaded, and list every decision and human step that stands in the way.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Release steps | `../../../../APP_STORE_CHECKLIST.md` | Sections 1 to 5 | In-flight work, code blockers, hardening, business setup, app record |
| Live status | `../../../../docs/references/status.md` | Current Snapshot, Open Blockers | What is already known to be open |
| Purchases | `../../../../docs/references/purchases.md` | Purchase Model, Backends and Debug Tools | What must and must not be in a Release build |
| Commands | `../../../../docs/references/commands-and-tooling.md` | Daily Commands, Xcode Project and XcodeGen | Checks and version settings |
| Device QA | `../../../../docs/references/simulator-and-device-qa.md` | Simulator Rules, App Unit Tests, Physical Roku Checks, Layout and Appearance Checks | What can be verified on this Mac and what needs hardware |
| Stale statements | `../../../../docs/references/spec-drift.md` | Release Docs | Checklist wording that no longer matches the repo |

## Process

1. Walk checklist sections 1 to 3 in order; re-run every check that can be run here and compare the result with the box state.
2. List the open decisions the checklist records, with the options it gives; do not decide them.
3. List the human-only items in sections 4 and 5 (agreements, banking, app record) and what the owner reports about each.
4. Confirm the version and build number that will be uploaded.
5. Write `output/[release-slug]-preflight.md` and pause at Checkpoint 1.
6. Record the owner's decisions in the same file, so Stage 02 reads them there.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 5 | Check results, open decisions with their options, human-only items still owed | Decide the open questions, confirm the Apple-side setup, and approve moving to store assets |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Evidence | Every "passes" claim has a command and its output from this run |
| No silent decisions | Open decisions are listed with options, not resolved by the agent |
| Checklist truth | No box is ticked for a check that was not run here or confirmed by the owner |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Preflight report | `output/[release-slug]-preflight.md` | Check results, decisions taken and still open, human steps, version and build number |
