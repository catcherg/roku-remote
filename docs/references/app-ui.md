# App UI Conventions

Canonical rules and traps for the SwiftUI app under `App/Clicker/`, outside purchases: structure, design tokens, remote input, discovery and onboarding, accessibility, and the project settings that shape the UI. Purchase screens and command gating live in `docs/references/purchases.md`.

## App Structure

- **Entry point:** `ClickerApp` (`App/Clicker/App/ClickerApp.swift`) creates one `EntitlementStore` and one `AppState(gate:)`, injects both as environment objects and applies `.tint(Theme.accent)`. No colour scheme is forced anywhere, so the app follows the system appearance.
- **Routing:** `ContentView` routes on `AppState.connection` (the `ConnectionState` enum from RokuKit) and `@AppStorage("hasOnboarded")`, nothing else. `.connected` shows `RemoteControlView`; every other state shows `DiscoveryView` once onboarded, else `OnboardingView`. Purchases never change the route.
- **One `AppState`:** `App/Clicker/App/AppState.swift` is a `@MainActor ObservableObject` and the single source of truth for the connection, the device list and commands. It owns the `ECPClient`, `SavedDeviceStore`, `IconCache`, the `ConsecutiveFailureTracker`, and the scan and recovery tasks. There are no per-feature view models: the only other `ObservableObject` types are `EntitlementStore` and `HapticEngine`. The end-to-end flow is in `docs/references/architecture.md` "Data Paths".
- **What views do:** read published state and call `AppState` methods (`send`, `launchChannel`, `beginHold`, `endHold`, `typeText`, `sendBackspace`, `fetchApps`, `startScan`, `connect`, `connectManually`, `disconnect`, `rename`, `forget`, `setDefault`). Views use RokuKit for value types such as `ECPKey`, `RokuDevice` and `RokuApp`.
- **What views must not do:** touch RokuKit networking directly. The rule, with the short list of URLs the app may build, is rule 4 in `docs/references/non-negotiables.md` "Non-Negotiables". Where those URLs live: `AppInfo` in `App/Clicker/DesignSystem/Theme.swift` for the two web links, `DiscoveryView` and `HelpView` for the iOS Settings deep link.
- **Previews:** `AppState()` works in a preview in any configuration. `EntitlementStore.preview()` and everything else in `DebugPurchaseBackend.swift` exist only in Debug, so a `#Preview` that uses them sits inside `#if DEBUG`, as the one at the bottom of `RemoteControlView.swift` does. The CI build is Debug and does not catch a miss; the Release build fails. The rule is in `docs/references/purchases.md` "Backends and Debug Tools".
- **Two places reach past the methods today:** `ChannelIconView` hands `app.client` to `IconCache`, and `SettingsView` reads `app.store.lastConnected` for the default checkmark. `store` is not a published property; `AppState.setDefault` calls `objectWillChange.send()` itself.
- **`perform` path:** each command method except `endHold` checks for a device, asks the gate, then runs the private `perform(countsAsKeyPress: true)` in a `Task`. `endHold` checks only for a device and runs `perform` uncounted. Anything new that makes the Roku do something must have the same shape. Gating detail is in `docs/references/purchases.md` "Entitlement and Gating".
  - Success: resets the failure streak, clears `isReconnecting`, reports a counted press to the gate.
  - `ECPError.httpError(403)`: sets `limitedModeDetected` and is not counted as a failure. The Roku is reachable but in Limited mode.
  - Any other error: `ConsecutiveFailureTracker.recordFailure()`. At the threshold passed in `AppState`, `beginRecovery()` sets `isReconnecting` and probes `device-info`; if no probe returns the same serial, the state becomes `.unreachable(device)`.
- **Outside `perform`:** `fetchApps` (handles 403 itself and returns `[]` on any error without recording a failure), `connectManually`, `autoReconnect`, and channel icon fetches.
- **Serial, not IP:** `autoReconnect`, the recovery probes and `upsert` all match devices by serial number. A known device seen at a new IP gets `store.updateIP`.
- **`connect(to:)` does no network check:** tapping a listed device sets `.connected` at once. An unreachable device only shows up after the failure threshold.
- **`.unreachable` is sticky:** `startScan` only moves `.disconnected` to `.discovering`, and `autoReconnect` only runs from `.disconnected`. The warning row in `DiscoveryView` stays until a device is connected.
- **One sheet slot on the remote:** `RemoteControlView` presents everything through the single `RemoteSheet` enum (`keyboard`, `channels`, `limitedHelp`, `paywall`), so the paywall can replace an open keyboard or channel sheet.
- **Navigation containers:** `ChannelGridView` and `ManualIPSheet` wrap themselves in a `NavigationStack`. `HelpView` and `PaywallView` do not, so a presenter that shows one in a sheet wraps it.
- **Settings entry:** `SettingsView` is reachable only from the gear in `DiscoveryView`. The remote's back chevron calls `app.disconnect()`.

## Design System

- **Tokens:** `Theme` in `App/Clicker/DesignSystem/Theme.swift` holds `background`, `surface`, `keyFill`, `keyPressed`, `accent`, `onAccent`, `statusConnected`, `statusReconnecting`, `pressAnimation` and `minTarget`. Dark values are literals (true black background); light values are system colours, switched by the private `dynamic(dark:light:)`. `accent` is the `AccentColor` asset, a teal.
- **On an accent fill:** text and glyphs use `Theme.onAccent` (black), never white. The comment on `onAccent` records the contrast ratios; white is too weak on the dark-mode teal. Used by the onboarding button and `PurchaseButtonLabel`.
- **Press feedback:** scale down plus a brighter fill, animated with `Theme.pressAnimation`. In use: the private `GridKeyStyle` in `RemoteControlView.swift` (grid keys), `CapsuleActionStyle` in `ButtonStyles.swift` (quick actions), and `HoldKeyButton`, which draws its own circle with the same treatment.
- **Unused style:** `RemoteKeyStyle` in `ButtonStyles.swift` has no call site, and it hard-codes `Color.black` where the token is `Theme.onAccent`.
- **Loading and status:** `.shimmer()` (`ShimmerModifier`) is the skeleton placeholder, used by the channel grid. `StatusPill` is the toolbar pill: a `statusConnected` dot, or a pulsing `statusReconnecting` dot, plus the device name.
- **Colours that bypass `Theme` today:** `.red` for the Power glyph and the manual IP error, `.yellow` for the reconnecting banner, black at low opacity for the `SwipeSurface` centre gradient, and white at low opacity for the `SwipeSurface` affordances (border, OK ring, OK text, resting chevrons) and the shimmer highlight. The white affordances sit on `Theme.surface`, which is a light system colour in light mode.
- **Haptics switch:** every haptic honours the UserDefaults key `hapticsEnabled` (on when unset), written by the Settings toggle through `@AppStorage`.
- **Two haptics implementations:** `HapticEngine` (prepared generators, defined at the bottom of `RemoteControlView.swift`, used only there) and the static `Haptics` enum in `App/Clicker/DesignSystem/Haptics.swift` (a new generator per call). The header comment in `Haptics.swift` lists Home as medium, which the code does not do; this table is what the code does.

| Event | Call | Strength |
|-------|------|----------|
| Swipe (one tick per swipe, even when it repeats), Home, Play or pause, Mute, Instant replay, Keyboard, Channels, Search, back to devices | `HapticEngine.tick()` | light |
| Select (tap on the surface), Back | `HapticEngine.thud(.medium)` | medium |
| Power | `HapticEngine.thud(.rigid)` | rigid |
| Hold key: on key-down, then repeating while held | `Haptics.light()` | light |
| Onboarding's final button; plans sheet closing after an unlock | `Haptics.medium()` | medium |

- **Disclaimer text:** `AppInfo.disclaimer` in `Theme.swift` is the source and `SettingsView` shows it in its footer. `HelpView` hard-codes the same sentence, so a wording change needs both. `AppInfo` also holds `privacyPolicyURL`, `termsURL` and `version`. The brand rules are in `docs/references/non-negotiables.md` "Non-Negotiables".

## Remote and Input

- **The remote screen:** `App/Clicker/Features/Remote/RemoteControlView.swift` holds the toolbar (back, `StatusPill`, Power), `SwipeSurface`, the key grid and the quick actions (Keyboard, Channels, Search). `RemoteView.swift` holds only a comment saying it is empty and safe to delete; it is still in the project's Sources phase.
- **Swipe surface:** four directions only. Travel under `tapThreshold` is a tap and sends Select. The dominant axis must beat the other by `dominanceRatio`, or the gesture is ignored; a diagonal is never guessed. The repeat count scales with `predictedEndTranslation` in `dragOrTap`, and `swipe(_:repeats:)` sends each repeat as its own `app.send` with a short sleep between them.
- **TV-only controls:** `isTV` is `app.device?.isTV ?? false`. It gates the Power toolbar button, the Mute key and the volume row. On a device that is not a TV the Mute slot holds Instant replay, so there is no dead button. `ECPKey.requiresTV` exists in RokuKit but the app does not use it. The rule itself is in `docs/references/non-negotiables.md` "Non-Negotiables".
- **Hold keys:** `HoldKeyButton` (volume down and up) sends key-down through `AppState.beginHold` and key-up through `AppState.endHold`; the Roku repeats in between.
  - The touch is tracked with `@GestureState`, which resets when the touch ends or is cancelled (a sheet opens, a call comes in, the app goes to the background). `onEnded` is not called for a cancelled touch, so relying on it leaves the Roku ramping the volume. `onDisappear` also calls `endHold`.
  - `beginHold` returns false when the gate refuses the press. Then nothing was sent: no `isHolding`, no haptic, no key-up.
  - Key-up is exempt from the press gate, so it always goes out: `docs/references/purchases.md` "Entitlement and Gating".
- **Keyboard sheet:** `KeyboardSheet` diffs the field against `previous` by common prefix on every change: removed characters become `sendBackspace(count:)`, added ones `typeText(_:)`. Return is labelled Send, sends `.enter` and dismisses. Autocorrection and autocapitalisation are off. The fixed-height detent is set at the presentation site in `RemoteControlView`, and the sheet draws its own grabber.
- **Keyboard trap:** the field starts empty on every presentation and is never read back from the Roku. `previous` advances even when `AppState` dropped the send or the send failed, so the phone's field and the Roku's field can diverge. `Lit_` encoding belongs to RokuKit: `docs/references/rokukit-and-ecp.md` "ECP Client".
- **Channels:** `ChannelGridView` loads with `app.fetchApps()`. An empty list and a failed request show the same "Couldn't load channels" state, because `fetchApps` returns `[]` for both. A tap calls `app.launchChannel` and dismisses.
- **Icon cache:** the `IconCache` actor looks in memory, then `Caches/ChannelIcons/{appID}.png`, then `ECPClient.icon`. It is keyed by app ID only (not per device), never evicts, treats empty data as a miss, ignores write errors and always names the file `.png`. These fetches run outside `AppState.perform`: not gated, not counted, no failure tracking, no Limited mode detection.
- **Limited mode:** the alert bound to `app.limitedModeDetected` is attached only to `RemoteControlView`. `connectManually` sets the flag too, and returns its own message for `ManualIPSheet` to show. The alert's "Show me the fix" button opens `HelpView` in the sheet slot. `HelpView` spells out the Roku menu path from `ROKU_REMOTE_PROJECT_ROADMAP.md` section 1.4, and its header comment requires the exact path.

## Discovery and Onboarding

- **Onboarding:** `OnboardingView` has two pages, the value proposition and the Local Network explainer. Its final button sets `hasOnboarded` and calls `app.startScan()`.
- **Local Network permission:** no code asks for the permission and nothing under `App/` detects a denial. On a first run the scan started from onboarding is the first local network activity, and the code relies on it to raise the iOS dialog (`ROKU_REMOTE_PROJECT_ROADMAP.md` section 1.3). The explainer page must stay ahead of that first scan.
- **Denied permission:** the only recovery is the "Open iOS Settings for Clicker" button (`UIApplication.openSettingsURLString`), shown in `DiscoveryView` when a scan ended with no devices, and in `HelpView`.
- **Launch:** `ContentView` calls `autoReconnect()` only when `hasOnboarded` is already true. A first run reaches its first scan through onboarding instead.
- **Device list:** `DiscoveryView` lists `app.devices`. `startScan` reloads the remembered devices first, then upserts scan results by serial as they arrive. Pull to refresh calls `startScan()`; the view scans on appear only when the list is empty and no scan is running. The context menu offers Rename and Forget.
- **Manual IP:** `ManualIPSheet` calls `AppState.connectManually(ip:)`, which checks the text with `SubnetMath.toUInt32`, then calls `device-info`, and returns a message for the user, or nil after connecting.
- **Settings:** `SettingsView` holds the purchase section (`docs/references/purchases.md` "Paywall Requirements"), the Haptics toggle, the device list (tap sets the default device that launch reconnects to, swipe forgets, context menu renames), Help, Terms of use, Privacy policy, the version and the disclaimer footer.
- **Discovery strategy and timeouts:** `docs/references/rokukit-and-ecp.md` "Discovery". Values are in `docs/references/architecture.md` "Key Numbers".

## Accessibility and Layout

- **The remote must fit without scrolling:** `ViewThatFits(in: .vertical)` picks the first of `RemoteMetrics.regular`, `.compact` and `.tight` that fits the height. The quick-action row uses `ViewThatFits(in: .horizontal)`: full titles, then smaller titles, then icons only. Icon-only labels keep their title for VoiceOver.
- **Dynamic Type:** the remote is capped at `.accessibility1`, because the glyphs outgrow the fixed key shapes beyond it. Every other screen scales fully.
- **Hit targets:** `Theme.minTarget` is the floor. `CapsuleActionStyle`, `RemoteMetrics.tight` and the plans sheet's Restore button use it.
- **Labels:** every control on the remote has a VoiceOver name: an `accessibilityLabel`, or the `Label` title on the quick actions. The Settings gear and the channel cells set one too. `SwipeSurface` is one accessibility element whose default action is Select, with named actions Up, Down, Left and Right. `HoldKeyButton` has a label and the button trait but defines no `accessibilityAction`.
- **Reduce Motion:** `ShimmerModifier` becomes a static dimmed placeholder, `StatusPill` stops pulsing and the lit chevron does not scale. The finger trail's fade is opacity only and is kept; its comments call that safe under Reduce Motion. The OK ring's select pulse does not read `reduceMotion` and still scales.
- **Plans sheet layout:** `docs/references/purchases.md` "Paywall Requirements".
- **What has been checked on which device:** `docs/references/simulator-and-device-qa.md` "Layout and Appearance Checks".

## Project Settings

- **Project files:** `App/project.yml` and the committed `App/Clicker.xcodeproj` describe the same two targets, `Clicker` and `ClickerTests`. To add, move or remove a file, follow `docs/references/commands-and-tooling.md` "Xcode Project and XcodeGen".
- **iPhone only, portrait only:** `TARGETED_DEVICE_FAMILY` is `1` on both targets, and `UISupportedInterfaceOrientations` lists only `UIInterfaceOrientationPortrait`.
- **Info.plist:** `App/Support/Info.plist` is checked in, and `info.properties` in `App/project.yml` repeats the four keys below. Change both together.

| Key | Value |
|-----|-------|
| `NSLocalNetworkUsageDescription` | `This app needs local network access to find and control Roku devices on your Wi-Fi.` |
| `UILaunchScreen` / `UIColorName` | `LaunchBackground` |
| `UISupportedInterfaceOrientations` | `UIInterfaceOrientationPortrait` |
| `ITSAppUsesNonExemptEncryption` | `false` |

- **Version:** the plist reads `$(MARKETING_VERSION)` and `$(CURRENT_PROJECT_VERSION)`, which are build settings in `App/project.yml` and the pbxproj. `APP_STORE_CHECKLIST.md` section 2 says to bump `CURRENT_PROJECT_VERSION` before every upload. `AppInfo.version` shows both in Settings.
- **Not present:** no `NSAppTransportSecurity`, no `NSBonjourServices`, no `.entitlements` file and no `CODE_SIGN_ENTITLEMENTS`. `APP_STORE_CHECKLIST.md` section 2 holds the open multicast entitlement decision and warns that signing fails if an entitlement that was not granted is claimed.
- **Privacy manifest:** `App/Clicker/PrivacyInfo.xcprivacy` is in the `Clicker` target's Resources phase. It declares no tracking, no tracking domains, no collected data types, and one accessed API category: `NSPrivacyAccessedAPICategoryUserDefaults` with reason `CA92.1`. The app shell's own UserDefaults keys are `hasOnboarded` and `hapticsEnabled`; the purchase key is in `docs/references/purchases.md` "Entitlement and Gating" and RokuKit's keys are in `docs/references/rokukit-and-ecp.md` "Models and Persistence".
- **Assets:** `App/Clicker/Assets.xcassets` holds `AccentColor` (light and dark teal), `LaunchBackground` (black in dark mode) and `AppIcon` (one 1024 by 1024 image). The build settings `ASSETCATALOG_COMPILER_GLOBAL_ACCENT_COLOR_NAME` and `ASSETCATALOG_COMPILER_APPICON_NAME` name them.
- **Scheme:** `Clicker` is the only shared scheme. Run and Test use Debug; Profile and Archive use Release. Its Debug-only purchase switches are in `docs/references/purchases.md` "Backends and Debug Tools".
- **Stack values:** the iOS deployment target and Swift version are in `docs/references/non-negotiables.md` "Locked Stack", and the bundle identifiers in its "Naming Conventions".
