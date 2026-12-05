# App Release Pipeline (`workflows/app-release/`)

Four-stage ICM pipeline for taking a build of Clicker to TestFlight and the App Store. `APP_STORE_CHECKLIST.md` stays the ordered source of release steps; the stages group its sections and keep the handoffs.

## Task Routing

| Stage | Go To | Description |
|-------|-------|-------------|
| 01 Preflight | `stages/01-preflight/CONTEXT.md` | Checklist sections 1 to 5: code readiness, open decisions, Apple-side setup |
| 02 Store Assets | `stages/02-store-assets/CONTEXT.md` | Checklist sections 6, 8, and 9, prepared ahead of section 7 on purpose (preparation only): products, URLs, listing text, screenshots |
| 03 Build and Upload | `stages/03-build-and-upload/CONTEXT.md` | Checklist section 7: Release build, archive handoff, TestFlight and sandbox tests |
| 04 Submit and Closeout | `stages/04-submit-and-closeout/CONTEXT.md` | Checklist sections 10 and 11: submission, rejection handling, launch, records |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Release steps | `../../APP_STORE_CHECKLIST.md` | Ordered steps with live checkbox state |
| Store text | `../../APP_STORE_LISTING.md` | Listing fields, purchase names, review notes, screenshot table |
| Purchases | `../../docs/references/purchases.md` | Products, gating, paywall requirements |
| Hard rules | `../../docs/references/non-negotiables.md` | Brand and trademark limits, who does what |
| Live status | `../../docs/references/status.md` | Current snapshot and open blockers |
