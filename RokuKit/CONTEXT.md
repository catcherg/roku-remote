# RokuKit (`RokuKit/`)

Swift package holding all networking for Clicker: the ECP HTTP client, device discovery, models, and device persistence. No UI imports.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Hard rules | `../docs/references/non-negotiables.md` | Non-Negotiables, Working Agreement | Networking stays here, async only; the test rule for public API |
| Package conventions | `../docs/references/rokukit-and-ecp.md` | Relevant section (Package Rules, ECP Client, Discovery, Models and Persistence, Testing) | Session timeouts, the SSDP switch, de-duplication, mocking |
| Constants | `../docs/references/architecture.md` | Key Numbers | Timeouts, port, concurrency, thresholds |
| Protocol spec | `../ROKU_REMOTE_PROJECT_ROADMAP.md` | §1.1 (endpoints, keys), §1.2 (discovery), §1.4 (Limited mode) | Authoritative ECP behavior |
| Stale spec text | `../docs/references/spec-drift.md` | Roadmap, App and Package Docs | Roadmap and comment claims that no longer match the code |
| Commands | `../docs/references/commands-and-tooling.md` | Daily Commands | Build, test, coverage, live smoke test |

## Process

1. Write or extend the XCTest case under `Tests/RokuKitTests/` first; every public API needs a unit test.
2. Implement under `Sources/RokuKit/` in the matching folder (`ECP/`, `Discovery/`, `Models/`, `Persistence/`), async/await only, with no UIKit or SwiftUI imports and no new package dependencies.
3. Mock the network through the session factory and the helpers in `Tests/RokuKitTests/Support/`; a unit test never reaches a real device.
4. Run `swift build` and `swift test` from `RokuKit/`.
5. If a public type or method changed, build the app target with the CI command so `App/` still compiles.
6. Live smoke tests against a physical Roku are a human step: prepare the command, the owner runs it and reports back.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Purity | No UIKit or SwiftUI import under `Sources/RokuKit/`; no dependency added to `Package.swift` |
| API tested | Every new or changed public member is exercised by a test in `Tests/RokuKitTests/` |
| Network isolation | Unit tests pass with no Roku on the network; live tests still skip without their environment variable |
| Checks green | `swift build` and `swift test` finish with 0 failures |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Package sources | `Sources/RokuKit/<area>/` | Swift 5.10 |
| Unit tests | `Tests/RokuKitTests/*Tests.swift` | XCTest |
