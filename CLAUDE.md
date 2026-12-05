# Clicker – Remote for Roku

iOS remote for Roku TVs and streaming devices, controlled over the local network with Roku's External Control Protocol (ECP). Bundle ID `com.catchergriffin.clicker`. This repo uses **Interpretable Context Methodology (ICM)**: read down the layers and stop as soon as you have what you need.

- `ROKU_REMOTE_PROJECT_ROADMAP.md` is the original project spec. Never load it in full; read only the section required (index in `docs/references/CONTEXT.md`).
- Later decisions replaced parts of it. Before acting on roadmap text, check `docs/references/spec-drift.md` ("Precedence").

## Folder Map

```text
roku-remote/
├── CLAUDE.md              (Layer 0: you are here, always loaded)
├── CONTEXT.md             (Layer 1: task routing and shared resources)
├── RokuKit/               (Layer 2: CONTEXT.md, Swift package, all networking)
├── App/                   (Layer 2: CONTEXT.md, SwiftUI iOS app and its tests)
├── website/               (Layer 2: CONTEXT.md, Astro landing site)
├── AppStore/              (Layer 2: CONTEXT.md, store screenshots and composer)
├── workflows/             (Layer 2/4: repeatable multi-stage ICM pipelines)
├── docs/references/       (Layer 3: canonical rules, status, commands, gotchas)
├── docs/plans/            (approved plans from the feature-phase pipeline)
├── ROKU_REMOTE_PROJECT_ROADMAP.md  (project spec, read selectively by § section)
├── WEBSITE.md             (website decision record)
└── APP_STORE_CHECKLIST.md, APP_STORE_LISTING.md  (release steps and store text)
```

## Triggers

| Keyword | Action |
|---------|--------|
| `status` | Read `docs/references/status.md` ("Current Snapshot") and scan `workflows/*/stages/*/output/` to show pipeline progress |
| `audit-context` | Check ICM guardrails in `docs/references/icm-conventions.md` across the repo |

## Routing

| You want to... | Go To |
|----------------|-------|
| Route any task or find shared resources | `CONTEXT.md` |
| Work on ECP, discovery, models, or persistence | `RokuKit/CONTEXT.md` |
| Work on SwiftUI screens, the design system, or purchases | `App/CONTEXT.md` |
| Work on the landing site or its legal and support pages | `website/CONTEXT.md` |
| Work on store listing text or screenshots | `AppStore/CONTEXT.md` |
| Run a repeatable multi-stage pipeline (feature or release) | `workflows/CONTEXT.md` |
| Check hard rules, live status, commands, or gotchas | `docs/references/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Any task (baseline) | `docs/references/non-negotiables.md` ("Non-Negotiables", "Working Agreement"; "Naming Conventions" when adding or renaming a file), matching area `CONTEXT.md` | Full roadmap, unrelated subsystem docs |
| Networking / discovery | `RokuKit/CONTEXT.md` + `rokukit-and-ecp.md` + roadmap §1.1 to §1.4 as needed | `app-ui.md`, `purchases.md`, `WEBSITE.md` |
| App UI | `App/CONTEXT.md` + `app-ui.md` | `purchases.md` (unless gating changes), `WEBSITE.md`, store docs |
| Purchases / paywall | `App/CONTEXT.md` + `purchases.md` | `rokukit-and-ecp.md`, website design sections |
| Website | `website/CONTEXT.md` + the matching `WEBSITE.md` section | App and RokuKit references |
| Store text / screenshots | `AppStore/CONTEXT.md` + the `APP_STORE_LISTING.md` block being edited | Other listing blocks, app and RokuKit references |
| Release pipeline | `workflows/app-release/CONTEXT.md` + the current `APP_STORE_CHECKLIST.md` section | Unrelated checklist sections, full listing text |

## Closeout Rule

After every task, follow the "After every task" list in `docs/references/non-negotiables.md` ("Working Agreement"): run the checks for the area, tick the matching box (roadmap, `APP_STORE_CHECKLIST.md`, or `WEBSITE.md`) if applicable, update `docs/references/status.md` ("Current Snapshot"), record any new gotcha or spec drift in the reference file that owns it, and make a Conventional Commit.
