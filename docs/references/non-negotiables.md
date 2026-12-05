# Non-Negotiables

Canonical home for the hard rules of Clicker – Remote for Roku, the working agreement between the owner and coding agents, the stack in use, and naming conventions. Rules are written as they stand on 2026-12-05. Where one replaced older roadmap text, the history is in `docs/references/architecture.md` section "Superseding Decisions" and the stale wording is listed in `docs/references/spec-drift.md`.

## Non-Negotiables

Stop and ask the user before making any exception to a rule in this list.

1. **Roku only.** The app controls Roku TVs and Roku streaming devices and nothing else. No other TV brand (`ROKU_REMOTE_PROJECT_ROADMAP.md` section 0).
2. **No backend, no accounts.** Everything happens between the phone and the Roku on the local network. Any feature that adds a server, an account system, or a non-Roku brand is rejected by default (roadmap Phase 7, "Hard rule"). Purchases go through Apple's StoreKit and add no server of the app's own.
3. **No ads, no analytics, no tracking.** `App/Clicker/PrivacyInfo.xcprivacy` declares no tracking and no collected data, and the store answer is "Data Not Collected" (`APP_STORE_CHECKLIST.md` section 9). The website carries no trackers, no cookies and no CDN (`WEBSITE.md` section "Stack").
4. **All networking lives in RokuKit.** Code under `App/` never creates a `URLSession`, never opens a socket and never builds an ECP URL. Views reach the Roku only through `AppState`. The only web and system URLs the app builds are the two web links `AppInfo.privacyPolicyURL` and `AppInfo.termsURL` and the iOS Settings deep link; `IconCache` also builds file paths for its cache folder. Do not add another kind.
5. **RokuKit stays a pure Swift package.** No UIKit or SwiftUI import and no third-party module. The allowed imports are listed in `docs/references/rokukit-and-ecp.md` section "Package Rules".
6. **One protocol.** Control is Roku ECP: plain HTTP to `http://{ip}:{port}` on the LAN, with the port in `docs/references/architecture.md` section "Key Numbers". Endpoints and key strings are in roadmap section 1.1. Do not invent endpoints or keys.
7. **Discovery must work without the multicast entitlement.** The subnet scan (`SubnetScanner`) is the path every build relies on, and manual IP entry is the last resort. SSDP (`SSDPDiscoverer`) stays switched off behind `SSDPDiscoverer.isEnabled` until Apple grants `com.apple.developer.networking.multicast` and the entitlement is added to the target. Never claim an entitlement that was not granted: signing fails (`APP_STORE_CHECKLIST.md` section 2). The app must be shippable on the scan alone (roadmap section 1.2, "Decision rule").
8. **TV-only controls.** Volume, mute and power controls are shown only when `device-info` reports `is-tv` as `true` (`RokuDevice.isTV`).
9. **Never block the main thread.** All networking is async/await, with the fixed timeouts in `docs/references/architecture.md` section "Key Numbers". A remote must feel instant: feedback first, request in the background (roadmap section 2.2, "Optimistic UI").
10. **Local Network permission.** `NSLocalNetworkUsageDescription` stays in `App/Support/Info.plist` and in `App/project.yml`. Onboarding explains why before the first network operation triggers the iOS prompt, and a recovery path with the Settings deep link must exist (roadmap section 1.3).
11. **Limited mode.** The app must notice a Roku whose "Control by mobile apps" setting blocks ECP and show the Help steps (roadmap section 1.4). How the code detects it is in `docs/references/rokukit-and-ecp.md` section "ECP Client".
12. **Brand and trademark.** The app is never named "Roku Remote". The name keeps the nominative form `Clicker – Remote for Roku`. No Roku logo and no Roku purple (`#662D91`) as a brand color (roadmap section 1.5, App Review Guideline 5.2), and no Roku trade dress in the name, the icon or the screenshots (roadmap Phase 6, task 3).
13. **Disclaimer.** "Not affiliated with or endorsed by Roku, Inc. Roku is a trademark of Roku, Inc." appears in the app's Settings (source: `AppInfo.disclaimer` in `App/Clicker/DesignSystem/Theme.swift`), in the footer of every website page (`WEBSITE.md` section "Page structure (index)") and in the store description (`APP_STORE_CHECKLIST.md` section 9).
14. **Pricing copy.** Since 2026-11-14 neither the website nor the store text may say "no subscriptions" or "one price", and neither shows a dollar amount (`WEBSITE.md` section "Business model", and the rules at the top of `APP_STORE_LISTING.md`). The purchase model itself is in `docs/references/purchases.md`.
15. **Boring over clever.** Prefer proven, simple approaches (roadmap section 0, "Non-negotiable constraints").

## Working Agreement

- **Phases:** roadmap section 3 defines Phases 0 to 7. Phases 0 to 6 each end with a Definition of Done (Phase 4 lists a test matrix in place of tasks). Phase 7 is a standing playbook with no Definition of Done. Roadmap section 5 says to work one phase at a time and never to close a phase with red CI or skipped tests. What the repo shows for each phase is in `docs/references/status.md` section "Phase History".
- **Release work:** `APP_STORE_CHECKLIST.md` is the ordered list. Its sections depend on the ones above them, except section 4, which starts at once and runs in parallel.
- **Human tasks:** tests on a physical Roku (roadmap section 5: the agent prepares the build and the test script, the developer runs it on hardware and reports back), everything in App Store Connect and the Apple Developer portal, signing, archiving and uploading a build, registrar and DNS changes, email forwarding, and GitHub Pages settings. An agent prepares these and never reports them as done.
- **Checkboxes follow evidence:** tick a box only for what was verified, and for a human task only after the owner confirms it.
- **Tests for RokuKit:** every public API of RokuKit needs a unit test. Run `swift test` in `RokuKit/` (`docs/references/commands-and-tooling.md` section "Daily Commands").
- **Tests for the app:** logic tests live in `App/ClickerTests/`. How they can and cannot be run on the owner's Mac is in `docs/references/simulator-and-device-qa.md` section "App Unit Tests". Read its "Simulator Rules" before booting any simulator.
- **Scope:** crashes and connectivity bugs are fixed now. Feature requests go to the version 1.1 backlog in roadmap Phase 7 and are not built before launch (roadmap Phase 5, task 3: "Do not expand scope").
- **Settled decisions:** `WEBSITE.md` records decisions that were settled with the user. Do not silently reopen them. When a decision does change, record it with its date in `docs/references/architecture.md` section "Superseding Decisions".
- **Signing material:** never commit certificates, provisioning profiles or signing requests. `.gitignore` excludes `*.p12`, `*.mobileprovision` and `*.certSigningRequest` under the heading "Signing".
- **Contact address:** the only published contact is `support@getclicker.me`. `WEBSITE.md` section "Legal pages" forbids publishing the developer's university email.
- **Project file and tools:** the Xcode project is edited by hand and XcodeGen is not installed without asking: `docs/references/commands-and-tooling.md` section "Xcode Project and XcodeGen".
- **After every task:**

1. Run the checks for the area you touched (`docs/references/commands-and-tooling.md` section "Daily Commands").
2. Tick the matching box in the roadmap's Definition of Done, in `APP_STORE_CHECKLIST.md`, or in `WEBSITE.md` section "Open items / blockers carried forward". Those three files hold the checkbox state for product work: never copy their boxes elsewhere.
3. Update `docs/references/status.md` section "Current Snapshot", and its other sections if a blocker or rough edge changed.
4. Put any new gotcha in the one reference file that owns the topic. If the change made a statement in an older document untrue, add it to `docs/references/spec-drift.md`.
5. Make a Conventional Commit (`docs/references/commands-and-tooling.md` section "Git and Tags").

## Locked Stack

| Layer | In use | Declared in |
|-------|--------|-------------|
| App | Swift 5.10, SwiftUI, iOS 16.0 minimum, iPhone only | `App/project.yml` |
| Networking package | RokuKit: swift-tools-version 5.10, platforms iOS 16 and macOS 13, `URLSession` for ECP, the `Network` framework for SSDP | `RokuKit/Package.swift` |
| Dependencies | Zero third-party dependencies in the app and in RokuKit. The app's only package is RokuKit, by local path | `App/project.yml`, `RokuKit/Package.swift` |
| Purchases | StoreKit 2, with a local StoreKit configuration file for tests | `App/Clicker/Features/Purchase/`, `App/Support/Clicker.storekit` |
| Tests | XCTest: `RokuKitTests` in the package, `ClickerTests` hosted by the app | `RokuKit/Package.swift`, `App/project.yml` |
| Project | XcodeGen spec plus a committed Xcode project | `App/project.yml`, `App/Clicker.xcodeproj` |
| CI and deploy | GitHub Actions | `.github/workflows/ci.yml`, `.github/workflows/deploy-website.yml` |
| Website | Astro `^7.2.4`, static output, with `@astrojs/sitemap`; Node 22; hosted on GitHub Pages | `website/package.json`, `website/astro.config.mjs`, `website/.nvmrc`, `.github/workflows/deploy-website.yml` |
| Store screenshots | Python 3 standard library and headless Google Chrome | `AppStore/compose_screenshots.py` |

- **Website limits:** vanilla Astro with no React or Vue islands unless a component needs client JavaScript, self-hosted fonts, and no CDN (`WEBSITE.md` section "Stack"). `astro` and `@astrojs/sitemap` are the only npm dependencies.
- **Locked means ask first:** nothing in this table changes without the user's approval. That covers adding any third-party dependency to the app or to RokuKit (roadmap section 0, "Tech stack (locked)"), and changing the iOS minimum or the Swift version.
- **Project settings:** version, build number, orientation and the Info.plist keys are in `docs/references/app-ui.md` section "Project Settings".

## Naming Conventions

- **App name:** `Clicker – Remote for Roku`, with an en dash, wherever the full name is shown. The short name, the Xcode target and the scheme are `Clicker`.
- **Bundle identifiers:** `com.catchergriffin.clicker` for the app and `com.catchergriffin.clicker.tests` for `ClickerTests`. Product identifiers extend the app's identifier: `docs/references/purchases.md` section "Purchase Model".
- **Repository name:** the GitHub repository and the root folder are named `roku-remote`. That name is historic and is not the product name.
- **App folders:** `App/Clicker/App/` (entry point, `AppState`, `ContentView`), `App/Clicker/DesignSystem/`, and one folder per feature under `App/Clicker/Features/`: `Channels`, `Discovery`, `Help`, `Keyboard`, `Onboarding`, `Purchase`, `Remote`, `Settings`.
- **View files:** a screen is `<Name>View.swift` (`DiscoveryView.swift`). Two sheets carry the suffix `Sheet` (`ManualIPSheet.swift`, `KeyboardSheet.swift`); `PaywallView.swift`, `HelpView.swift` and `ChannelGridView.swift` are also shown as sheets and keep the suffix `View`.
- **RokuKit folders:** `Models`, `ECP`, `Discovery` and `Persistence` under `RokuKit/Sources/RokuKit/`.
- **Test files:** `<Subject>Tests.swift`. Package test helpers sit in `RokuKit/Tests/RokuKitTests/Support/`. App tests sit in `App/ClickerTests/`.
- **Stored keys:** RokuKit prefixes its `UserDefaults` keys with `rokukit.` (`docs/references/rokukit-and-ecp.md` section "Models and Persistence"). The app's own keys are plain camel case: `hasOnboarded`, `hapticsEnabled`, `freeKeyPressesUsed`.
- **Debug launch arguments:** prefixed `-ClickerDebug`: `docs/references/purchases.md` section "Backends and Debug Tools".
- **Website files:** one file per route in `website/src/pages/` (lowercase, `.astro`) and PascalCase components in `website/src/components/`.
- **Store locales:** `en-US` and `es-MX`, for both listing text and screenshot folders. Screenshot file names are in `docs/references/commands-and-tooling.md` section "Screenshot Pipeline".
- **Commits and tags:** commit types, scopes and tag patterns are in `docs/references/commands-and-tooling.md` section "Git and Tags".
