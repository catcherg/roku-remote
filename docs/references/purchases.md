# Purchases

Canonical home for the purchase model: products and identifiers, prices, the free key press allowance, the entitlement policy, command gating, the StoreKit backends, what the plans sheet must show, and the purchase tests. Prices, the allowance, the trial length and the product identifiers are written here and in no other file under `docs/references/`.

## Purchase Model

- **Model in force:** free download. The remote works for 10 key presses that the Roku accepted (`FreePreview.keyPressAllowance`), then a plan is needed: a weekly auto-renewable subscription whose introductory offer is a 3-day free trial, or a one-time lifetime unlock. In the code since commit `4a553ff` (2026-11-14). The history, and the roadmap text this replaces, are in `docs/references/architecture.md` "Superseding Decisions" and `docs/references/spec-drift.md` "Roadmap".

| Plan | `PurchaseProduct` | Identifier | Declared in `App/Support/Clicker.storekit` |
|------|-------------------|------------|--------------------------------------------|
| Weekly | `.weekly` | `com.catchergriffin.clicker.weekly` | `RecurringSubscription` in group "Clicker", period `P1W`, price 6.99, free introductory offer of one `P3D` period, Family Sharing off |
| Lifetime | `.lifetime` | `com.catchergriffin.clicker.unlock` | `NonConsumable`, price 24.99, Family Sharing on |

- **Identifiers must match in three places:** `PurchaseProduct` in `App/Clicker/Features/Purchase/Entitlement.swift`, `App/Support/Clicker.storekit`, and App Store Connect. The exact App Store Connect setup is `APP_STORE_CHECKLIST.md` section 6, "In-app purchases (must match the code exactly)". `EntitlementPolicyTests.testProductIdentifiers` pins the two strings.
- **Old names:** the lifetime product keeps the `.unlock` suffix from the earlier one-time unlock. `APP_STORE_CHECKLIST.md` section 6 says not to create the old `com.catchergriffin.clicker.trial` product in App Store Connect.
- **Real prices are not set in the repo:** every price the app shows is read from the App Store at runtime. 6.99 and 24.99 are the values in `Clicker.storekit` (storefront USA), repeated as the samples `$6.99` and `$24.99` in `DebugPurchaseBackend`, `FakeAppStore` and the tests. `APP_STORE_CHECKLIST.md` section 6 leaves the App Store Connect prices to the owner ("or your choice").
- **`Clicker.storekit` is a test fixture:** it is in the `ClickerTests` Resources phase only, and the Run action of the `Clicker` scheme points at it. `App/project.yml` states that it never ships inside the app; do not add it to the `Clicker` target.
- **Where the numbers are repeated:** `APP_STORE_LISTING.md` (its opening says to change the text when the allowance, trial length or period change in the app), `APP_STORE_CHECKLIST.md` (its header and sections 3, 6, 7, 9 and 10), `WEBSITE.md` section "Business model" and the site copy (trial length only: `website/src/components/Hero.astro`, `website/src/components/ValueProps.astro`, `website/src/components/Faq.astro`, `website/src/pages/terms.astro`, the meta description in `website/src/pages/index.astro`, which spells the number as a word, and the share card `website/public/og-image.png`, which has to be re-rendered), `DebugPurchaseBackend`, `FakeAppStore`, and the tests named under "Testing".
- **Fallback:** the earlier one-time model (7-day trial, then a $4.99 unlock) is recoverable at commit `b93df83`. `APP_STORE_CHECKLIST.md` section 10 names it as the fallback if App Review rejects the weekly price under guideline 3.1.2.

## Entitlement and Gating

- **Source of truth:** `EntitlementStore` in `App/Clicker/Features/Purchase/EntitlementStore.swift`, `@MainActor`, one instance for the whole app. It is the environment object the purchase screens read and the `CommandGate` that `AppState` asks. What is owned is read from StoreKit on every `refresh()` and never saved on the device.
- **The only local state:** the count of used free presses, in UserDefaults under `freeKeyPressesUsed`. The key is a private constant in `EntitlementStore` and is repeated as a literal twice in `DebugPurchaseBackend.swift` and once in `EntitlementStoreTests`; a rename needs all four. Nothing in the code ties the count to the Apple Account.
- **Policy:** `EntitlementPolicy.access(for:)` in `Entitlement.swift` is a pure function from `OwnedPurchases` to `Access`.

| `Access` | When | Key presses |
|----------|------|-------------|
| `.loading` | StoreKit has not answered yet | all allowed, none counted |
| `.notEntitled(lapsed: false)` | nothing owned and no subscription record | allowed while free presses remain, then refused |
| `.notEntitled(lapsed: true)` | a subscription record in state `expired` or `revoked` | same, with whatever free presses were left |
| `.subscribed(record)` | state `subscribed`, `inGracePeriod` or `inBillingRetry` (`SubscriptionRecord.isActive`) | unlimited, not counted |
| `.lifetime` | lifetime owned, whatever the subscription state | unlimited, not counted |

- **Undecided, failed renewals:** staying unlocked through the billing grace period and through billing retry is what the code does today, not a settled policy. `APP_STORE_CHECKLIST.md` section 2 holds the open item "Decide what a failed renewal does", with the cost of each choice. `testGracePeriodStaysUnlocked`, `testBillingRetryStaysUnlocked` and `testGracePeriodAndBillingRetryStayUnlocked` pin today's behaviour.
- **The gate:** `CommandGate` has `mayPress()`, asked before a command, and `didPress()`, told once the Roku accepted it. `AppState` holds the gate weakly; `ClickerApp` keeps the store alive as a `@StateObject`. A nil gate means no limit, which is how the remote's preview builds `AppState()`.
- **What is gated and counted:** `send`, `launchChannel`, `beginHold`, `typeText` and `sendBackspace` each ask once and count once per call.
  - One call is one press whatever it sends: `typeText` with any length of text, `sendBackspace(count:)` with any count.
  - A fast swipe calls `send` once per repeat, so one swipe can use several presses.
  - A press that fails, or that the Roku answers with 403, is not counted.
  - `endHold` is never gated and never counted: a key-up must always go out.
  - `fetchApps`, channel icon fetches, scanning and `connectManually` do not ask the gate.
- **Not atomic:** `mayPress()` only reads the counter, and the counter moves in `didPress()` after the Roku has answered. Presses sent before earlier ones are answered all pass, so more than the allowance can reach the TV. The stored count stops at the allowance.
- **Paid use does not use up free presses:** `didPress()` counts only while access is `.notEntitled`.
- **A refused press opens the plans sheet:** `mayPress()` sets `paywallRequested` only when it refuses a press, not when the last free press is used. `RemoteControlView` observes the flag, puts `.paywall` in its single sheet slot (replacing an open keyboard or channel sheet) and resets the flag. `refresh()` also clears it once access is unlocked.
- **Refused hold:** `AppState.beginHold` returns false, and `HoldKeyButton` then sends nothing and has nothing to release.
- **When access is re-read:** at launch (`load()`, called from `ContentView`), on every event from `purchaseUpdates()`, when the scene becomes active, after a purchase or a restore, and just after `currentPeriodEnds` (`scheduleCheckAtPeriodEnd`).
- **Routing:** purchases never change the route. See `docs/references/app-ui.md` "App Structure".

## Backends and Debug Tools

- **The seam:** the `PurchaseBackend` protocol in `App/Clicker/Features/Purchase/PurchaseBackend.swift` (`loadOffer`, `ownedPurchases`, `purchase`, `restore`, `purchaseUpdates`).

| Backend | Defined in | Used by |
|---------|------------|---------|
| `StoreKitPurchaseBackend` | `PurchaseBackend.swift` | Release always; Debug unless the stand-in is switched on |
| `DebugPurchaseBackend` | `DebugPurchaseBackend.swift`, whole file inside `#if DEBUG` | Debug builds launched with `-ClickerDebugStore YES`, and SwiftUI previews |
| `FakeAppStore` | `App/ClickerTests/FakeAppStore.swift` | `EntitlementStoreTests` |

- **Release:** `ClickerApp.makeEntitlementStore()` returns `EntitlementStore()`, whose default backend is `StoreKitPurchaseBackend`.
- **Debug:** it returns `EntitlementStore.debug()`: real StoreKit unless `-ClickerDebugStore YES` is passed. The `-ClickerDebugDaysAhead` clock is injected either way.
- **DEBUG-only code:** `DebugPurchaseBackend`, `EntitlementStore.debug()`, `debugClock()`, `preview(keyPressesUsed:)` and the Paywall `#Preview`. Anything that uses them, `#Preview` blocks included, must also sit inside `#if DEBUG`, or the Release configuration and archiving fail to compile. Commit `b93df83` fixed exactly that in `RemoteControlView.swift`. Where `DEBUG` is defined: `docs/references/commands-and-tooling.md` "Xcode Project and XcodeGen".

| Launch argument (Debug builds) | Effect |
|--------------------------------|--------|
| `-ClickerDebugStore YES` | use `DebugPurchaseBackend` instead of StoreKit |
| `-ClickerDebugStoreReset YES` | start from a new pretend account; also removes `freeKeyPressesUsed` |
| `-ClickerDebugStoreCancelSubscription YES` | auto-renew off: the pretend subscription ends with its current period |
| `-ClickerDebugStoreBilling grace` or `retry` | the last renewal failed |
| `-ClickerDebugStoreBoughtElsewhere YES` | the account already owns Lifetime; only Restore reveals it |
| `-ClickerDebugDaysAhead 4` | run as if it were 4 days later |

- **Argument traps:** the four `-ClickerDebugStore...` switches below the first are read only inside `DebugPurchaseBackend`, so they do nothing without `-ClickerDebugStore YES`. The `Clicker` scheme and `App/project.yml` carry `-ClickerDebugStore YES` and `-ClickerDebugDaysAhead 4`, both disabled; the other four are not in the scheme.
- **Stand-in behaviour:** `DebugPurchaseBackend` keeps its pretend account in UserDefaults under `ClickerDebugStore.*` keys, uses sample prices, bills a 3-day trial then a week at a time, pauses briefly in `purchase` and `restore`, and its update stream finishes at once, so it never announces a change.
- **StoreKit configuration in Xcode:** the scheme's Run action references `App/Support/Clicker.storekit`; its Test action has no StoreKit reference. `StoreKitIntegrationTests` loads the file by name from the test bundle.
- **`StoreKitPurchaseBackend` traps:**
  - Ownership comes from `Transaction.currentEntitlements`. That cannot tell a grace period or billing retry from a lapse, so the record comes from `Product.SubscriptionInfo.status(for:)`, falling back to the transaction alone when status is unavailable.
  - With no current entitlement, `Transaction.latest(for:)` separates "lapsed" from "never subscribed".
  - Unknown status states map to `.expired`. With several statuses (Family Sharing) the first active one wins.
  - `purchaseUpdates()` listens to `Transaction.updates`, finishing verified transactions, and to `Product.SubscriptionInfo.Status.updates`.
  - `restore()` calls `AppStore.sync()` and turns a user cancel into `CancellationError`, for which `EntitlementStore.restore()` shows no notice.
- **Offer loading:** `EntitlementStore.loadOffer()` shares one request between callers, keeps a known offer on screen while it is re-fetched, and marks the offer stale when the subscription record changes, because trial eligibility may have changed.
- **Release check still open:** checking on a real iPhone that a Release build holds no debug backend, no debug switches and no `.storekit` file is an open item in `APP_STORE_CHECKLIST.md` section 2.

## Paywall Requirements

- **The sheet:** `PaywallView` in `App/Clicker/Features/Purchase/PaywallView.swift`, presented from the remote after a refused press and from Settings through "See Plans" (shown only while access is `.notEntitled`). It has a Close button and dismisses itself when access becomes unlocked.
- **Guideline 3.1.2:** `APP_STORE_CHECKLIST.md` section 6 lists what the plans sheet must show. Where each item lives today:

| Requirement | Where |
|-------------|-------|
| Price per period and trial length | `PlanCopy.weeklyPrice`, on the Weekly plan card |
| Renews automatically until cancelled | `PlanCopy.weeklyDetail` on the card, and `PlanCopy.disclosure(for:offer:)` beside the purchase button |
| Terms of Use and Privacy Policy links | `legalLinks`, from `AppInfo.termsURL` and `AppInfo.privacyPolicyURL` |
| Restore reachable from the sheet | "Restore Purchases" in `actions` |
| Restore reachable from Settings | `restoreButton` in `SettingsView` (not shown to lifetime owners) |

- **Re-check is open:** that checklist item asks for a re-check on the final build. It records a simulator pass on 2026-11-17 that used the debug store's prices.
- **Nothing is hard-coded:** every price, period and trial length on the sheet and in Settings comes from `PurchaseOffer`, built from the App Store products. When the products cannot be loaded the offer is `.unavailable`: the sheet explains, and the button reads "Try Again" and only re-runs `loadOffer()`. Never add a fallback price (`testOfferUnavailableThenRetry`).
- **Only promise a trial the account can get:** `StoreKitPurchaseBackend.loadOffer()` sets `freeTrial` only when the introductory offer is a free trial and `isEligibleForIntroOffer` is true. With `freeTrial` nil, no copy may mention a trial (`testNoTrialIsPromisedWhenTheAccountHasNone`).
- **Price and terms wording goes through `PlanCopy`:** the plan cards' price and detail lines, the purchase button title and the disclosure. `PlanCopyTests` pins exact strings, so a wording change there is also a test change. The sheet's title, its "included" text, the status line and the notice messages are literals outside `PlanCopy`.
- **Where the renewal terms are repeated in other words:** `website/src/pages/terms.astro` ("Plans and payment"), `website/src/components/Faq.astro` ("How does paying work?"), `website/src/pages/support.astro` ("Plans and billing"), and the plan paragraph of each description in `APP_STORE_LISTING.md` ("ABOUT THE WEEKLY PLAN" in English, "SOBRE EL PLAN SEMANAL" in Spanish). A change to what the terms say (the cancellation deadline, where to cancel, what renews) has to reach all of them; a rewording that keeps the meaning does not.
- **A notice replaces the disclosure:** while `EntitlementStore.notice` is set, its message is shown in place of the selected plan's disclosure beside the button. The plan cards still carry the price line and the renewal detail.
- **Layout:** at accessibility text sizes (`pinsActions` false) the terms and buttons scroll with the plans instead of being pinned in the bottom safe-area inset. When pinned and the height is under the `isShort` threshold, the artwork is dropped and the plans come before the "included" text, so both plans show without scrolling.
- **Settings purchase section:** `purchaseSection` in `SettingsView` shows, by `Access` state, the plan name, free presses left, "See Plans", the renewal or end date, a billing warning, "Manage Subscription" (Apple's `manageSubscriptionsSheet`), "Upgrade to Lifetime" and "Restore Purchases".
- **Lifetime does not cancel Weekly:** a subscriber who buys Lifetime keeps a running subscription. Settings warns a lifetime owner whose subscription still renews (`subscriptionStillRenews`) and offers "Manage Subscription".
- **Store metadata:** the required Terms of Use link in the App Store description is in `APP_STORE_CHECKLIST.md` section 6, the listing's text rules are at the top of `APP_STORE_LISTING.md`, and product display names are in its section "In-app purchase names".
- **What was checked on which device:** `docs/references/simulator-and-device-qa.md` "Layout and Appearance Checks".

## Testing

- **Where:** `App/ClickerTests/`, a unit-test bundle hosted by the app (`TEST_HOST` is `Clicker.app`, sources use `@testable import Clicker`). None of it runs with `swift test`. How to run it on the owner's Mac, and what cannot run there: `docs/references/simulator-and-device-qa.md` "App Unit Tests".

| Class | File in `App/ClickerTests/` | Tests | Needs |
|-------|-----------------------------|-------|-------|
| `EntitlementPolicyTests` | `EntitlementPolicyTests.swift` | 13 | nothing: pure policy and the product identifiers |
| `PlanCopyTests` | `EntitlementPolicyTests.swift` | 6 | nothing: pure wording and `BillingPeriod` |
| `EntitlementStoreTests` | `EntitlementStoreTests.swift` | 29 | `FakeAppStore`, `TestClock` and a throwaway UserDefaults suite; no StoreKit |
| `StoreKitIntegrationTests` | `StoreKitIntegrationTests.swift` | 3 | an `SKTestSession` over `Clicker.storekit`, so the Xcode test runner |

- **Run history:** the last recorded results are in `docs/references/simulator-and-device-qa.md` "App Unit Tests". Current state: `docs/references/status.md` "Open Blockers".
- **Test conventions:** a new `EntitlementStore` over the same UserDefaults suite is a relaunch; one over a wiped suite against the same `FakeAppStore` is a reinstall on the same Apple Account. `EntitlementStoreTests` and `StoreKitIntegrationTests` each use a UUID-named suite and remove it in `tearDown`; the two pure classes touch no UserDefaults.
- **Driving the fake:** `FakeAppStore` scripts outcomes (`setNextPurchaseOutcome`, `setRestoreResult`, `setOfferFailure`, `setPrices`) and announces outside changes through the update stream (`updateSubscription`, `convertTrialToPaid`, `grantLifetimeFromElsewhere`, `revokeLifetime`). Tests wait with the local `waitUntil` helper; none calls `refresh()`.
- **Pinned values:** `testTheAllowanceIsTenKeyPresses` pins the allowance, `testProductIdentifiers` the identifiers, `PlanCopyTests` the plan wording, and `StoreKitIntegrationTests` the 3-day trial, the one-week period and Family Sharing on Lifetime as declared in `Clicker.storekit`. Changing one of these also means changing its test and the places listed under "Purchase Model".
- **Adding a test file:** it has to be registered in the project by hand. See `docs/references/commands-and-tooling.md` "Xcode Project and XcodeGen".
- **CI:** what CI does and does not run for the app is in `docs/references/commands-and-tooling.md` "CI and Deploy".
- **Sandbox and TestFlight:** the manual purchase test list is `APP_STORE_CHECKLIST.md` section 7.
