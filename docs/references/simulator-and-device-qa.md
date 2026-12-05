# Simulator and Device QA

Canonical for how simulators are handled on the owner's Mac, how the app's unit tests can and cannot be run there, which checks need a physical Roku, and which layout checks are on record. Machine observations are dated: re-check them before relying on them.

## Simulator Rules

- **One simulator at a time:** on 2026-11-17 four simulators booted together made the owner's Mac unusable. Since then: boot at most one, do everything needed on it, shut it down with `xcrun simctl shutdown <udid>`, then boot the next.
- **Smallest device that answers the question:** the iPad simulator is the heaviest. Use it only for the iPad check.
- **No simulator for text or code work:** boot one only when a step needs a running app.
- **Look before booting:** `xcrun simctl list devices available` is read-only. On 2026-12-05 it listed one runtime, iOS 26.5, with every device shut down:

| Family | Devices available on 2026-12-05 |
|--------|---------------------------------|
| iPhone | iPhone 17, iPhone 17 Pro, iPhone 17 Pro Max, iPhone 17e, iPhone Air |
| iPad | iPad (A16), iPad mini (A17 Pro), iPad Air 11-inch (M4), iPad Air 13-inch (M4), iPad Pro 11-inch (M5), iPad Pro 13-inch (M5) |

- **No iPhone SE in that list:** `APP_STORE_CHECKLIST.md` section 3 records checks on an iPhone SE (3rd generation) simulator on 2026-11-17. It is not available on 2026-12-05, so the small-screen check cannot be repeated on it as things stand.
- **Devices the repo names for a job:** iPhone 17 in the checklist's test command; iPhone 17 Pro Max for App Store captures (`AppStore/compose_screenshots.py` header); iPhone 17 Pro for the website screenshots (`WEBSITE.md` section "Assets"); iPad (A16) for the compatibility-mode check.
- **Network:** roadmap section 1.3 says the simulator shares the Mac's network, so discovery and ECP work in it when the Mac is on the same Wi-Fi as a Roku.
- **Capture and status bar commands:** `docs/references/commands-and-tooling.md` section "Screenshot Pipeline". `WEBSITE.md` section "Round-3 decisions" adds `xcrun simctl status_bar <udid> clear` to restore the bar afterwards.
- **Purchase screens without StoreKit:** the Debug-only launch arguments are in `docs/references/purchases.md` section "Backends and Debug Tools".
- **Screens behind a connection:** `ContentView` shows the remote only while `AppState.connection` is `.connected`, and the keyboard sheet and the channel grid open from the remote. To see or capture them, a simulator needs a Roku that answers `device-info`: a real one on the Mac's network, or a stand-in. The 2026-11-17 checks used a stand-in that is not in the repo. Ask the owner for one before planning a capture or a visual check of those screens. The onboarding, device list, Settings and plans sheet need no Roku.
- **No taps from the command line:** `xcrun simctl` can boot a device, install and launch an app, and take a screenshot, but it has no command that taps or swipes. Moving through the app needs the owner at the simulator or a UI automation tool, and the repo records neither an install and launch command line nor an automation script. Say so in a plan or handoff instead of assuming the capture can be scripted.

## App Unit Tests

- **What they are:** `ClickerTests` is a unit-test bundle hosted by the app (`TEST_HOST` is `Clicker.app`, and every test file has `@testable import Clicker`). `swift test` cannot run it. It needs the app built for a simulator.
- **Classes:** `EntitlementPolicyTests`, `PlanCopyTests`, `EntitlementStoreTests` and `StoreKitIntegrationTests`. Which are pure and which need a StoreKit test session: `docs/references/purchases.md` section "Testing".
- **The documented command,** from `APP_STORE_CHECKLIST.md` section 1:

```bash
xcodebuild test -project App/Clicker.xcodeproj -scheme Clicker -destination 'platform=iOS Simulator,name=iPhone 17'
```

- **It does not work on the owner's Mac:** observed 2026-11-12 and 2026-11-14 with Xcode 26.6 on macOS 27.2. `xcodebuild test` launches the test host suspended, hangs for about 7 minutes, then fails with "The test runner hung before establishing connection". Never wait on it.
- **StoreKit Testing is blocked too:** `SKTestSession` and the scheme's `.storekit` file could not be activated on those dates.
- **What does work:** plain `xcodebuild build` and `xcodebuild build-for-testing`.
- **Re-check first:** run `xcodebuild -version` and `sw_vers`. On 2026-12-05 they print Xcode 26.6 (17F113) and macOS 27.2 (26B123), the same pair as in November. The blocker itself was not re-tested that day. The checklist's own fix is to update Xcode, then run the command above.
- **Workaround used for the logic tests (an outline, not a copy-paste command; the exact command line is recorded nowhere):**
  1. Build with `xcodebuild build-for-testing -project App/Clicker.xcodeproj -scheme Clicker -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO`. On its own this step proves that `ClickerTests` compiles, which the CI build does not. It succeeded on 2026-12-05.
  2. Launch the app in one simulator with `xcrun simctl launch`.
  3. Inject the test bundle through the environment: `DYLD_INSERT_LIBRARIES` pointing at `libXCTestBundleInject.dylib`, plus `XCInjectBundleInto` and `XCTestBundlePath`.
  4. Pass `-XCTest <Classes>` to choose the classes to run.
- **If the launch line cannot be reconstructed:** report the logic tests as compiled, not run. Whoever next gets the workaround running records the exact commands for steps 2 to 4 here.
- **What the workaround cannot run:** tests that need real StoreKit. `StoreKitIntegrationTests` creates `SKTestSession(configurationFileNamed: "Clicker")` in `setUp`. Say plainly in any report that those tests did not run. Never count them as run.
- **StoreKit file and the scheme:** the shared scheme attaches `Support/Clicker.storekit` to the Run action only. The integration tests load it by name from the test bundle's resources.
- **Last recorded results:** commit `4a553ff` (2026-11-14) reports 48 logic tests passing in the iPhone 17 simulator and `StoreKitIntegrationTests` compiled but never run. Commit `8ef0033` (2026-11-17) changed app code and says the hosted unit tests were not run. The checklist box for the app unit tests is unticked.
- **CI gives no cover:** `docs/references/commands-and-tooling.md` section "CI and Deploy".
- **RokuKit is separate:** its tests run on the Mac with `swift test` and need no simulator. See `docs/references/commands-and-tooling.md` section "Daily Commands".

## Physical Roku Checks

- **Who runs them:** roadmap section 5 makes physical-device tests a human task. The agent prepares the build and the test script, the owner runs them on hardware and reports back. The rule itself is in `docs/references/non-negotiables.md` section "Working Agreement".
- **Never report a hardware check as done from a simulator run:** the checks on record below ran in the simulator against a stand-in Roku (commit `b7a7d8f`). The checklist marks each one as a simulator check and names the stand-in only for the free-preview item. No stand-in Roku server is tracked in the repo.
- **Live smoke tests:** `LiveSmokeTests` in `RokuKit/Tests/RokuKitTests/LiveSmokeTests.swift` is the script for roadmap Phase 1 task 8. The command is in `docs/references/commands-and-tooling.md` section "Daily Commands". How the skip switches work is in `docs/references/rokukit-and-ecp.md` section "Testing". A run is still owed: the roadmap's Phase 1 Definition of Done asks for one against a physical Roku, and none is recorded (`docs/references/status.md` section "Open Blockers").
- **Finding the address:** the file's header says the IP is on the Roku under Settings, Network, About.
- **The Mac must be on the Roku's network:** `testSubnetScanFindsTheRoku` scans the LAN of the machine that runs the test and asserts the roadmap's Phase 1 discovery limit.
- **`ROKU_SMOKE_FULL` moves the TV:** `testFullControl` presses Home, Down, Up and Search, types text, presses Back and Home, launches the first installed channel and returns Home. Warn the owner before asking for that run.
- **Hardening matrix:** roadmap section 3, Phase 4 "Test matrix" (11 items). `APP_STORE_CHECKLIST.md` section 3 lists it as one unticked box: nothing in it is recorded as passed on a real Roku.
- **Other open hardware items in the checklist:**

| Checklist section | Needs |
|-------------------|-------|
| 2 | A Release-config build on a real iPhone, checked for no Debug purchase backend, no `.storekit` file and no console warnings. A simulator Release build on 2026-11-17 had no `.storekit` file and no debug switches |
| 7 | The sandbox purchase checks on a real device through TestFlight |
| 9 | The channel-grid screenshot, which needs a real Roku for its icons |
| 10 | An unlisted demo video of the iPhone controlling a real TV, for the review notes |

- **Free-preview check is simulator-only so far:** the free presses, the held-key stop and the plans sheet opening were checked on 2026-11-17 in the simulator against a stand-in Roku, not real hardware (checklist section 3, commit `b7a7d8f`).
- **Capture naming:** the App Store images were captured against a stand-in named "Living Room TV" (`APP_STORE_LISTING.md` section "Screenshots"). For website captures on the real device, `WEBSITE.md` says not to rename the owner's Roku.

## Layout and Appearance Checks

- **What is on record:** one pass, on 2026-11-17, in the simulator only. Sources: `APP_STORE_CHECKLIST.md` section 3 and commit `8ef0033`.

| Device (simulator) | Screens checked |
|--------------------|-----------------|
| iPhone SE (3rd generation) | Every screen, also at the largest text size |
| iPhone 17 Pro Max | Remote and intro |
| iPhone 17 Pro | Plans sheet |
| iPad (A16), compatibility mode | Remote, device list, Settings, plans sheet |

- **Defects that pass found, all fixed in `8ef0033`:** the remote's bottom row wrapped mid-word on every phone and ran off the screen on the SE; the volume glyphs collided at the largest text size; the purchase button's white label was unreadable on the dark-mode teal; the plans sheet hid the Lifetime plan below the fold on short screens; a hold that was interrupted never sent its key-up.
- **What a layout pass must cover, per the checklist:** the smallest screen (iPhone SE), the largest (Pro Max), Dynamic Type at its largest size, and an iPad in compatibility mode. The app is iPhone-only, but the checklist warns that App Review often tests on an iPad and rejects a broken layout there under 2.1 or 4.0.
- **Plans sheet:** it must keep the price, the renewal terms and Restore visible at every size. A pass on 2026-11-17 with the debug store's prices found them on the iPhone SE, iPhone 17 Pro and iPad. Checklist section 6 says to re-check on the final build. The requirements are in `docs/references/purchases.md` section "Paywall Requirements".
- **Appearance:** App Store captures are dark. The command is in `docs/references/commands-and-tooling.md` section "Screenshot Pipeline". The 2026-11-17 record names no light-mode layout pass; commit `8ef0033` gives contrast figures for the purchase button in both modes.
- **Not on record:** roadmap Phase 3 lists a full VoiceOver pass in its Definition of Done. Neither the checklist nor any commit message mentions one.
- **Order of work:** one device at a time, per "Simulator Rules". Plan the pass as a sequence.
- **How the layout adapts:** `docs/references/app-ui.md` section "Accessibility and Layout".
