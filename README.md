# Clicker – Remote for Roku

![CI](https://github.com/catcherg/roku-remote/actions/workflows/ci.yml/badge.svg)

A premium, dark-mode-first iOS remote for Roku TVs and streaming devices. One-time purchase, no ads, no accounts, no backend — all control happens over your local network via Roku's External Control Protocol (ECP).

## Structure

- `RokuKit/` — Swift Package containing all networking (discovery + ECP). Zero UI imports, fully unit-tested.
- `App/` — SwiftUI iOS app (see `App/XCODE_SETUP.md` to create the Xcode project).
- `website/` — Astro landing page, live at https://getclicker.me (auto-deploys from `main`). See `website/README.md` to run it and `WEBSITE.md` for design/product decisions.
- `AppStore/` — App Store screenshots and the script that composes them. Release steps are in `APP_STORE_CHECKLIST.md`, listing text in `APP_STORE_LISTING.md`.
- `ROKU_REMOTE_PROJECT_ROADMAP.md` — authoritative project spec. Work phases strictly in order.
- `docs/references/` — canonical rules, live status, commands and gotchas for coding agents. `docs/plans/` holds approved plans.
- `workflows/` — repeatable multi-stage pipelines (`feature-phase/`, `app-release/`) with human-editable handoffs.
- Agent context follows the Interpretable Context Methodology (ICM): `CLAUDE.md` and `CONTEXT.md` route agents to each area's `CONTEXT.md`, the pipelines in `workflows/`, and the references in `docs/references/`.

## Development

```bash
cd RokuKit && swift test          # Swift package tests
npm run dev --prefix website      # website at http://localhost:4321
```
---

*Not affiliated with or endorsed by Roku, Inc. Roku is a trademark of Roku, Inc.*
