# iOS App (`App/`)

SwiftUI iPhone app: screens, design system, the purchase flow, the Xcode project, and the hosted unit tests. It reaches Roku devices only through RokuKit.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Hard rules | `../docs/references/non-negotiables.md` | Non-Negotiables | No networking in UI, TV-only controls, brand rules |
| App conventions | `../docs/references/app-ui.md` | Relevant section (App Structure, Design System, Remote and Input, Discovery and Onboarding, Accessibility and Layout, Project Settings) | The `AppState` path, tokens, haptics, hold keys |
| Purchases | `../docs/references/purchases.md` | Relevant section (only for purchase, entitlement, or plans-sheet work) | Products, gating, debug store, paywall requirements |
| Commands and project files | `../docs/references/commands-and-tooling.md` | Daily Commands, Xcode Project and XcodeGen | The CI and Release build lines; adding or removing files without XcodeGen |
| Verification | `../docs/references/simulator-and-device-qa.md` | Relevant section (only when running the app or its tests) | One simulator at a time, test runner limits |
| Stale spec text | `../docs/references/spec-drift.md` | App and Package Docs, Roadmap (only when a roadmap section is read) | Roadmap layout and `XCODE_SETUP.md` claims that no longer hold |
| Plan terms | `../WEBSITE.md` | "Business model" (purchase copy only) | Plans-sheet copy stays in step with the site's Terms page |

## Process

1. Work in the feature folder under `Clicker/Features/<Feature>/`; shared visuals go in `Clicker/DesignSystem/`.
2. Send every device command through `AppState`; views never build ECP requests or own a network session.
3. Use the tokens and button styles from `Clicker/DesignSystem/`; do not add one-off colors or anything from Roku's trade dress.
4. For a new or removed file under `Clicker/` or `ClickerTests/`, edit `Clicker.xcodeproj/project.pbxproj` by hand. A file outside those folders, a build setting, or a scheme change goes into `project.yml` as well.
5. Keep purchase logic behind the existing protocols and cover policy or store changes with tests in `ClickerTests/`.
6. Build the app target with the CI command. After a change to purchase code, previews, or anything inside `#if DEBUG`, run the Release build line too.
7. The CI build does not compile `ClickerTests`: when tests or the logic they pin change, compile and run them as "App Unit Tests" in the simulator reference describes. If the change is visual, check it on one simulator.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Networking boundary | No `URLSession` and no ECP URL construction under `Clicker/` |
| TV-only controls | Volume, mute, and power appear only when the connected device reports `isTV` |
| Project agreement | Every source file on disk is in `project.pbxproj`, settings and scheme match `project.yml`, and `plutil -lint` passes on the pbxproj |
| Brand | No "Roku Remote" naming, no Roku logo or purple; the disclaimer is still shown in Settings |
| Build | The app target builds for the simulator with the CI command, and in Release when Debug-only code was touched |
| App tests | When tests or the logic they pin changed, the test bundle compiles, and the report says which tests ran and which did not |
| Dependencies | No package added beyond the local RokuKit |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Screens and features | `Clicker/Features/<Feature>/` | SwiftUI |
| Design system | `Clicker/DesignSystem/` | Swift |
| App unit tests | `ClickerTests/*Tests.swift` | XCTest (hosted in the app) |
| Project definition | `project.yml`, `Clicker.xcodeproj/` | XcodeGen spec and committed project |
