# Reference Library

Canonical Layer 3 documentation for Clicker. Every rule lives in one file below. Load only the specific section required by your task.

## Reference Routing

| Topic | File | Key Sections |
|-------|------|--------------|
| Hard rules, scope, workflow | `non-negotiables.md` | Non-Negotiables, Working Agreement, Locked Stack, Naming Conventions |
| System design, numbers, decisions | `architecture.md` | Product Summary, Data Paths, Repo Layout, Key Numbers, Superseding Decisions |
| Live progress and blockers | `status.md` | Current Snapshot, Open Blockers, Known Rough Edges, Phase History |
| Stale statements in older docs | `spec-drift.md` | Precedence, Roadmap, Website Docs, Release Docs, App and Package Docs |
| CLI, Xcode project, CI, tags | `commands-and-tooling.md` | Daily Commands, Xcode Project and XcodeGen, Website Tooling, Screenshot Pipeline, CI and Deploy, Git and Tags |
| Simulator and hardware checks | `simulator-and-device-qa.md` | Simulator Rules, App Unit Tests, Physical Roku Checks, Layout and Appearance Checks |
| RokuKit package, ECP, discovery | `rokukit-and-ecp.md` | Package Rules, ECP Client, Discovery, Models and Persistence, Testing |
| SwiftUI app conventions | `app-ui.md` | App Structure, Design System, Remote and Input, Discovery and Onboarding, Accessibility and Layout, Project Settings |
| Purchases and entitlement | `purchases.md` | Purchase Model, Entitlement and Gating, Backends and Debug Tools, Paywall Requirements, Testing |
| ICM rules for this repo | `icm-conventions.md` | Five-Layer Hierarchy, Core Rules, Canonical Spec Documents, Trigger Keywords, Quality Guardrails |

## Roadmap Selective Section Map

`ROKU_REMOTE_PROJECT_ROADMAP.md` is the original project spec. Never load the entire file. Read only the section needed, then check `spec-drift.md` ("Roadmap") for anything in it that no longer holds:

| Need | Section in the roadmap |
|------|------------------------|
| Product, constraints, locked stack | §0 |
| ECP endpoints and key names | §1.1 |
| Discovery strategies and the multicast entitlement | §1.2 |
| Local network permission, Roku "Limited" mode | §1.3, §1.4 |
| Trademark and App Review rules, budget | §1.5, §1.6 |
| Repo structure and design principles | §2.1, §2.2 |
| Phase tasks and Definitions of Done | §3 (Phase 0 to Phase 7) |
| Risk register | §4 |
| How phases are run with an agent | §5 |

## Other Spec Documents

| Document | Read When | Section Guide |
|----------|-----------|---------------|
| `../../WEBSITE.md` | Any website change | "Stack", "Design", "Page structure (index)", "Business model", "Beta email form", "Legal pages", "Assets", the decision rounds, "Open items / blockers carried forward" |
| `../../APP_STORE_CHECKLIST.md` | Release work | Numbered sections 1 to 11, worked in order |
| `../../APP_STORE_LISTING.md` | Store text or screenshots | "English (U.S.)", "Spanish (Mexico)", "In-app purchase names", "App Review notes", "Screenshots" |
