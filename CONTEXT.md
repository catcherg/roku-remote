# Clicker Workspace

Layer 1 task router. Pick the row matching your task, open its Layer 2 `CONTEXT.md`, and load only the Layer 3 sections listed in its Inputs table.

## Task Routing

| Task Type | Go To | Description |
|-----------|-------|-------------|
| ECP client, discovery, models, device persistence | `RokuKit/CONTEXT.md` | UI-free Swift package, unit-tested against a mocked network |
| SwiftUI screens, design system, haptics, onboarding | `App/CONTEXT.md` | iPhone app driven by one `AppState` and the connection state |
| Purchases, entitlement, plans sheet | `App/CONTEXT.md` | StoreKit 2 plans, free-preview gating, purchase tests |
| Landing page, legal and support pages | `website/CONTEXT.md` | Static Astro site published to GitHub Pages |
| Store listing text and screenshots | `AppStore/CONTEXT.md` | Paste-ready listing fields and the screenshot composer |
| Plan, implement, verify, and close out a feature or roadmap phase | `workflows/feature-phase/CONTEXT.md` | 4-stage pipeline: plan -> implement -> verify -> closeout |
| Ship a build to TestFlight or the App Store | `workflows/app-release/CONTEXT.md` | 4-stage pipeline: preflight -> store assets -> build and upload -> submit and closeout |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Reference library index | `docs/references/CONTEXT.md` | Routing for all Layer 3 docs and the selective roadmap section map |
| Hard rules and working agreement | `docs/references/non-negotiables.md` | Invariants, scope limits, brand rules, locked stack, naming |
| Architecture and key numbers | `docs/references/architecture.md` | Data paths, repo layout, constants, decisions that replaced roadmap text |
| Live project status | `docs/references/status.md` | Current snapshot, open blockers, rough edges, phase history |
| Stale statements in older docs | `docs/references/spec-drift.md` | Precedence rule and what no longer holds in the roadmap, website, and release docs |
| Commands and tooling | `docs/references/commands-and-tooling.md` | Daily commands, Xcode project handling, website tooling, CI, tags |
| Simulator and device QA | `docs/references/simulator-and-device-qa.md` | Simulator rules, app unit tests, physical Roku checks |
| ICM repo conventions | `docs/references/icm-conventions.md` | 5-layer architecture, triggers, and quality guardrails |
| Project spec | `ROKU_REMOTE_PROJECT_ROADMAP.md` | Original spec (always load selectively by § section) |
| Website decision record | `WEBSITE.md` | Settled product, design, and copy decisions for the site |
| Release checklist | `APP_STORE_CHECKLIST.md` | Ordered release steps with live checkbox state |
| Store listing text | `APP_STORE_LISTING.md` | App Store Connect fields, review notes, screenshot table |
| Approved plans | `docs/plans/` | Plans written by the feature-phase pipeline |
