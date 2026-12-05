# Architecture

Canonical home for how the pieces of the repo connect, the repo layout, every numeric constant of RokuKit and the app shell, and the dated decisions that replaced text in `ROKU_REMOTE_PROJECT_ROADMAP.md`. All values were read from the code on 2026-12-05.

## Product Summary

Clicker – Remote for Roku is an iPhone app that finds Roku TVs and streaming devices on the local Wi-Fi network and controls them with Roku's External Control Protocol (ECP). The remote is a swipe surface with a key grid, a keyboard sheet that types on the TV, and a channel grid. The app is a free download: a short free preview of key presses, then a weekly subscription with a free trial or a one-time lifetime unlock. Products, prices and the allowance are in `docs/references/purchases.md` section "Purchase Model".

- **No backend:** the app talks to the Roku over the LAN and to Apple's StoreKit, and to nothing else. The website is static.
- **Repository:** `https://github.com/catcherg/roku-remote`, default branch `main`.
- **Release state:** version 1.0.0 is not on the App Store yet. Live state is in `docs/references/status.md` section "Current Snapshot".

## Data Paths

- **Control path:** a view calls an `AppState` method (`send`, `launchChannel`, `beginHold`, `typeText`, `sendBackspace`). `AppState.mayPress()` asks the `CommandGate`, which is the app's `EntitlementStore`. If the press is allowed, `AppState.perform` runs the matching `ECPClient` call in a `Task`, and `ECPClient` sends the HTTP request to the Roku. On success `perform` records the success and, for a counted press, calls `didPress()` on the gate.
- **Key-up:** `AppState.endHold` does not ask the gate. The rule and its reason are in `docs/references/purchases.md` section "Entitlement and Gating".
- **Failure path:** in `perform`, `ECPError.httpError(403)` sets `limitedModeDetected` and is not counted as a failure. Any other error goes to the `ConsecutiveFailureTracker`. At the threshold `beginRecovery` sets `isReconnecting` (the banner), probes the device with `deviceInfo(ip:)`, and sets `.unreachable(device)` when every probe fails. Thresholds and counts are in "Key Numbers".
- **Discovery:** `AppState.startScan` shows the saved devices at once, creates a new `DiscoveryCoordinator` and reads its `discover()` stream. The coordinator runs `SSDPDiscoverer` and `SubnetScanner` at the same time and drops repeated serial numbers. `AppState.upsert` updates the list and writes a changed IP to `SavedDeviceStore`. Package details: `docs/references/rokukit-and-ecp.md` section "Discovery".
- **Manual IP entry:** `AppState.connectManually(ip:)` checks the text with `SubnetMath.toUInt32`, then calls `deviceInfo(ip:)` and connects, or returns a message for the sheet to show.
- **Reconnect on launch:** when `hasOnboarded` is already true at launch, `ContentView` calls `AppState.autoReconnect()`. It reads `SavedDeviceStore.lastConnected`, sends one `deviceInfo(ip:)` to the saved IP and connects when the serial number matches. When that probe fails or the serial differs it starts a scan. With no saved device it returns at once, and `DiscoveryView` starts a scan itself when its device list is empty.
- **Connection state machine:** `ConnectionState` is defined in RokuKit with the cases `.disconnected`, `.discovering`, `.connected(RokuDevice)` and `.unreachable(RokuDevice)`. `AppState.connection` is the only instance and `ContentView` routes on it (`docs/references/app-ui.md` section "App Structure").
- **Persistence:** saved devices and the last connected serial are in `UserDefaults` through `SavedDeviceStore`. The app adds `hasOnboarded`, `hapticsEnabled` and the free key press counter. `IconCache` keeps channel icons in memory and as files in a `ChannelIcons` folder of the caches directory. Nothing leaves the device.
- **Purchase path:** `ClickerApp` creates one `EntitlementStore` and passes it to `AppState(gate:)`. The store reads what is owned through a `PurchaseBackend` and turns it into an `Access` value with `EntitlementPolicy.access(for:)`. A refused press sets `paywallRequested`, and `RemoteControlView` presents `PaywallView`. `ContentView` loads the store at start and refreshes it each time the app becomes active. Details: `docs/references/purchases.md` section "Entitlement and Gating".
- **Website:** `website/` builds to static files that GitHub Pages serves. The only client script is the beta form in `website/src/components/Beta.astro`, which posts to Formspree once its endpoint constant is set.
- **Store assets:** `AppStore/compose_screenshots.py` turns raw simulator captures into store screenshots, and `APP_STORE_LISTING.md` holds the store text. Neither is part of the app build.

## Repo Layout

| Path | Holds |
|------|-------|
| `RokuKit/` | Swift package with all networking: ECP client, discovery, models, saved-device persistence, and its tests |
| `App/Clicker/` | SwiftUI app sources: `App/`, `DesignSystem/`, `Features/`, the asset catalog and `PrivacyInfo.xcprivacy` |
| `App/ClickerTests/` | App unit tests (purchase logic), hosted by the app |
| `App/Support/` | `Info.plist` and the local StoreKit configuration `Clicker.storekit` |
| `App/project.yml`, `App/Clicker.xcodeproj` | XcodeGen spec and the committed Xcode project |
| `website/` | Astro site: `src/pages/`, `src/components/`, `src/layouts/`, `src/styles/`, `public/` |
| `AppStore/` | `compose_screenshots.py`, raw captures in `raw/`, composed images in `screenshots/` |
| `.github/workflows/` | `ci.yml` and `deploy-website.yml` |
| `.claude/` | Vendored design and interview skills, and `launch.json` (website dev server) |
| `docs/references/` | Canonical rules, status, commands and gotchas for coding agents |
| `docs/plans/` | Approved plans for features and phases (none yet on 2026-12-05) |
| `workflows/` | Staged pipelines for a feature or phase and for an App Store release; stage outputs are git-ignored |
| `ROKU_REMOTE_PROJECT_ROADMAP.md` | Original project spec: protocol facts, phases, Definitions of Done, risks |
| `WEBSITE.md` | Website decision record |
| `APP_STORE_CHECKLIST.md`, `APP_STORE_LISTING.md` | Release steps with live checkboxes, and the store text |
| `README.md`, `App/XCODE_SETUP.md`, `website/README.md` | Human-facing introductions; parts are stale (`docs/references/spec-drift.md`) |

## Key Numbers

| What | Value | Defined in |
|------|-------|------------|
| ECP port | 8060 | `ECPClient.port` |
| ECP command timeout | 2 s | Default `timeout` of `ECPClient.makeSession(timeout:protocolClasses:)` |
| Subnet scan probe timeout | 1 s | Default `client` argument of `SubnetScanner.init` |
| Subnet scan probes in flight | 32, floor of 1 | Default `maxConcurrent` of `SubnetScanner.init` |
| SSDP listen window | 4 s | Default `window` of `SSDPDiscoverer.init` |
| SSDP multicast target | 239.255.255.250, port 1900 | `SSDP.multicastHost`, `SSDP.multicastPort` |
| SSDP search headers | `ST: roku:ecp`, `MX: 3` | `SSDP.mSearchString` |
| SSDP default | Off (`false`) | `SSDPDiscoverer.isEnabled` |
| Largest subnet scanned in full | 1024 usable hosts; above that the scan is cut to the /24 around the phone's own address | `SubnetMath.maxHosts` |
| Consecutive failures before recovery | 3 | `ConsecutiveFailureTracker(threshold: 3)` in `AppState`; the type's default is also 3 |
| Recovery probes | 5, with a 2 s sleep before each | `AppState.beginRecovery` |
| ECP keys | 30 cases, 14 of them TV-only | `ECPKey`, `ECPKey.requiresTV` |
| Scan time limit in the live smoke test | Under 10 s | `LiveSmokeTests.testSubnetScanFindsTheRoku` |
| RokuKit line coverage target | 85% (roadmap Phase 1); reported by CI, not enforced | Step name in `.github/workflows/ci.yml` |
| Press animation | 0.12 s ease-out | `Theme.pressAnimation` |
| Minimum hit target | 44 pt | `Theme.minTarget` |
| Hold-key haptic tick | Every 0.15 s | `HoldKeyButton` |

- **Timeouts are not shared constants:** each is a default argument. The trap that follows is in `docs/references/rokukit-and-ecp.md` section "ECP Client".
- **Not in this table:** purchase numbers are only in `docs/references/purchases.md`. Where the app version and build number are set is in `docs/references/app-ui.md` section "Project Settings". The deployment target is in `docs/references/non-negotiables.md` section "Locked Stack".

## Superseding Decisions

Each row is a decision recorded in the repo that replaced roadmap text. The roadmap was last edited on 2026-08-19 (commit `c400b39`) and was not rewritten afterwards. The stale sentences are listed one by one in `docs/references/spec-drift.md` section "Roadmap".

| Date | Decision | Canonical source | Roadmap text it replaces |
|------|----------|------------------|--------------------------|
| 2026-07-13 | App sources live in `App/Clicker/` | First commit `406bd2a` | Section 2.1: `App/RokuRemote/` |
| 2026-07-14 | iPhone only (`TARGETED_DEVICE_FAMILY: 1`) | `App/project.yml` since commit `61dd233`; restated in `APP_STORE_CHECKLIST.md` section 3 | Phase 4 matrix item 8, which left the choice open |
| 2026-07-16 | The remote is a swipe surface (`RemoteControlView`), not a circular d-pad. `DPadView.swift` was deleted on 2026-08-19 | Commits `4b36252` and `d8127c1` | Phase 2 task 5, Phase 3 tasks 2 and 7 |
| 2026-08-19 | Free download with a timed free trial and a one-time unlock, in place of a paid-upfront app. Replaced again on 2026-11-14 | Roadmap section 0, edited in commit `c400b39` | The earlier paid-upfront plan |
| 2026-08-19 | The website is an Astro static site with no accounts and no waitlist system | `WEBSITE.md`, commit `c400b39` | Section 0 stack line "plain HTML/CSS", the `website/` tree in section 2.1, Phase 5 task 5 |
| 2026-08-27 | The site is published at getclicker.me through GitHub Pages. The domain is a temporary revival and the permanent one is undecided | `WEBSITE.md` section "What it is", commit `e45ecb6` | Phase 5 task 4: "Local-only" |
| 2026-11-14 | Weekly auto-renewable subscription with a free trial plus a lifetime unlock, after a free preview counted in key presses | `WEBSITE.md` section "Business model", the header of `APP_STORE_CHECKLIST.md`, commit `4a553ff` | Section 0 "Business model", Phase 6 tasks 1 and 2 and its Definition of Done, risk 5 |
| 2026-11-15 | The release build is archived in Xcode and uploaded through Organizer by the owner | `APP_STORE_CHECKLIST.md` section 7 (added in commit `9a34d64`) | Phase 5 task 1 and Phase 6 task 4: a GitHub Actions release workflow |
| 2026-11-15 | External beta testers are optional | `APP_STORE_CHECKLIST.md` section 7 | Phase 5 task 2 and its Definition of Done (10 or more testers) |
| 2026-11-15 | Store screenshots are made at the 6.9 inch size only. The script and the first images followed on 2026-11-17 | `APP_STORE_CHECKLIST.md` section 9 (since commit `9a34d64`), `APP_STORE_LISTING.md` section "Screenshots" and `AppStore/compose_screenshots.py` (commit `b7a7d8f`) | Phase 6 task 2: 6.7 inch and 6.1 inch |
| 2026-12-05 | Agent rules live in `docs/references/`, one file per topic, instead of one rules file at the repo root | `docs/references/icm-conventions.md` | Section 2.3 and section 5 item 1 |

- **Fallback kept on purpose:** the one-time purchase model is recoverable at commit `b93df83` (`APP_STORE_CHECKLIST.md` header and section 10).
- **Adding a row:** a new row needs a date and a source in the repo (a document section or a commit). Then list the sentences it made untrue in `docs/references/spec-drift.md`.
