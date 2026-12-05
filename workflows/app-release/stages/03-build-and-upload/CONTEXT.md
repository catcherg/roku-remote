# Stage 03: Build and Upload (`03-build-and-upload`)

Prepare a Release build that is safe to archive, hand the archive and upload to the owner, and script the TestFlight and sandbox checks.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 handoff | `../02-store-assets/output/[release-slug]-assets.md` | Full file | State of products and metadata |
| Release steps | `../../../../APP_STORE_CHECKLIST.md` | Section 7, and the Release build item in section 2 | TestFlight and sandbox purchase tests |
| Project settings | `../../../../docs/references/commands-and-tooling.md` | Xcode Project and XcodeGen, Daily Commands | Version and build number, project agreement, build commands |
| Purchases | `../../../../docs/references/purchases.md` | Backends and Debug Tools, Testing | Debug-only code that must not ship; what the unit tests already pin, so the sandbox script covers the rest |
| Device QA | `../../../../docs/references/simulator-and-device-qa.md` | Simulator Rules, Physical Roku Checks | One simulator at a time; checks that need the real device |

## Process

1. Set the build number for this upload in both `App/project.yml` and the Xcode project.
2. Build the Release configuration and check what the checklist asks of it (no debug purchase backend, no `.storekit` file in the bundle, no console warnings).
3. Write out the archive and upload steps for the owner exactly as the checklist gives them; the agent does not sign or upload.
4. Turn the sandbox purchase tests in checklist section 7 into a script the owner can follow, with a place to record each result.
5. Pause at Checkpoint 1; when the owner reports results, record them in `output/[release-slug]-build.md`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | Release build findings, archive and upload steps, sandbox test script | Archive, upload, run the device and sandbox tests, and report each result |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Build number | Higher than the last uploaded build and identical in `project.yml` and the Xcode project |
| Release contents | Debug purchase code and the `.storekit` file are absent from the Release build |
| Human results recorded | Every sandbox and device test is marked passed, failed, or not run, as the owner reported it |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Build handoff | `output/[release-slug]-build.md` | Version and build number, Release findings, owner-reported test results |
