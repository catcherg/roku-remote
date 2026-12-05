# Stage 03: Verify (`03-verify`)

Run the checks that CI runs, plus the ones only this Mac or a human can run, and record exactly what was and was not verified.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 handoff | `../02-implement/output/[slug]-impl.md` | Full file | What changed and which checks apply |
| Commands | `../../../../docs/references/commands-and-tooling.md` | Daily Commands, CI and Deploy | Exact commands |
| Simulator and device QA | `../../../../docs/references/simulator-and-device-qa.md` | Full file (if `App/` changed) | Simulator rules, app test limits, hardware checks |
| Hardening matrix | `../../../../ROKU_REMOTE_PROJECT_ROADMAP.md` | §3 Phase 4 test matrix (if connectivity behavior changed) | Real-world failure cases |

## Process

1. If `RokuKit/` changed, run `swift build` and `swift test` in `RokuKit/` and record the executed, skipped, and failed counts.
2. If `App/` or `RokuKit/` changed, build the app target with the CI command.
3. If app logic changed, run the app unit tests the way `simulator-and-device-qa.md` ("App Unit Tests") describes, and state plainly which tests could not be run.
4. If the UI changed, check it on one simulator at a time and save screenshots in `output/`.
5. If `website/` changed, run the website build.
6. List the checks that need a physical Roku or another human step, with the exact command or steps for the owner.
7. Complete the Audit table and save commands, counts, and paths to `output/[slug]-verify.md`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Results so far and the hardware or account steps only the owner can do | Run the human steps and report back, or accept them as open items |

## Audit

| Check | Pass Condition |
|-------|---------------|
| CI parity | Every CI job the change touches passes locally (RokuKit build and test, app build, website build) |
| Honest reporting | Each check is marked run, not run, or human-only; nothing unrun is reported as passed |
| Simulator discipline | At most one simulator was booted at a time, and it was shut down afterward |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Verification report | `output/[slug]-verify.md` | Commands run, pass counts, screenshots, open human steps |
