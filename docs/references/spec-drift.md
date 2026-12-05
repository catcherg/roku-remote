# Spec Drift

Older documents and comments were not rewritten when decisions changed. This file is the canonical list of statements that are no longer true, so that nobody acts on them. It does not fix them. When a stale statement is corrected at its source, delete its bullet here. Checked against the repo on 2026-12-05.

## Precedence

When two sources disagree, the higher one in this list wins.

1. **Running code and its tests** show what is implemented. No document overrides them on what the app does today.
2. **`WEBSITE.md`** wins for the website: roadmap Phase 5 task 4 calls it authoritative. Its section "Business model" is marked "authoritative, per user 2026-11-14" and wins for the purchase model and pricing copy.
3. **`APP_STORE_CHECKLIST.md`** wins for release steps and their order, and its header states the pricing model since commit `4a553ff`. **`APP_STORE_LISTING.md`** wins for store text: the checklist says to paste from it.
4. **`ROKU_REMOTE_PROJECT_ROADMAP.md`** remains the source for the ECP protocol (section 1.1), the discovery strategy (1.2), Local Network privacy (1.3), Limited mode (1.4), trademark rules (1.5), and the phase tasks and Definitions of Done (section 3), except where a bullet below or a row in `docs/references/architecture.md` section "Superseding Decisions" says otherwise.
5. **`README.md`, `App/XCODE_SETUP.md`, `website/README.md` and source comments** describe; they decide nothing.

- **Rules:** the rules in force are in `docs/references/non-negotiables.md`. Code that breaks one of them is a bug to raise with the user, not a new decision.
- **No rule fits:** if two sources disagree and nothing above settles it, ask the user. Do not pick the more convenient one.

## Roadmap

`ROKU_REMOTE_PROJECT_ROADMAP.md` was last edited on 2026-08-19 (commit `c400b39`).

- **Purpose line, section 0 "Business model", Phase 6 task 1 and Definition of Done, risk 5:** one-time purchase after a timed free trial at a fixed price, "no subscriptions", trial gating, a "strong end-of-trial screen". **Now:** a free preview counted in key presses, then a weekly subscription with a free trial or a lifetime unlock. The only trial is the weekly plan's introductory offer: the app runs no trial clock and has no end-of-trial screen. The plans sheet opens on the first refused press or from Settings (`docs/references/purchases.md`).
- **Section 1.5, Phase 3 goal, Phase 4 goal:** "Paid apps get extra App Review scrutiny", "one fair price", "A paid app". **Now:** the app is free with in-app purchases (`APP_STORE_CHECKLIST.md` section 9).
- **Section 0, stack:** "Static landing page: plain HTML/CSS" with "free-tier email capture". **Now:** an Astro site (`docs/references/non-negotiables.md` section "Locked Stack"), and the email form is not connected.
- **Section 1.1:** "Volume/Power/Input keys only work on Roku TVs". **Now:** `ECPKey.requiresTV` also marks the channel keys, and the remote screen gates volume, mute and power on `RokuDevice.isTV`.
- **Section 1.1:** "success = HTTP 200 with empty body". **Now:** `ECPClient` accepts any status from 200 to 299 and does not read the body of a command response.
- **Section 1.2 and risk 1:** SSDP is called "primary" in section 1.2 while risk 1 says the subnet scan "is the primary path". **Now:** both sources run at the same time, SSDP is switched off, and the scan finds every device (`docs/references/rokukit-and-ecp.md` section "Discovery").
- **Section 1.2, Strategy B:** "Enumerate the local /24 subnet". **Now:** any subnet up to `SubnetMath.maxHosts` usable hosts is scanned in full. Only larger ones are cut to a /24.
- **Section 2.1, repository tree:** `App/RokuRemote/`, a d-pad `Remote/` screen, no `Purchase` feature, no app tests, `website/index.html`, `styles.css` and `privacy.html`, and one workflow that runs "on every push". **Now:** see `docs/references/architecture.md` section "Repo Layout".
- **Section 2.2:** "One `@Observable` (or `ObservableObject`) view model per feature". **Now:** one `AppState` for the whole app, plus `EntitlementStore` for purchases.
- **Section 2.2:** RokuKit is testable by "injecting fake UDP transports". **Now:** there is no injectable UDP transport and the SSDP socket path has no test.
- **Section 2.3 and section 5 item 1:** a root `CLAUDE.md` to be created "verbatim" from a template of 10 rule lines (the file committed in `406bd2a` had 11: it added the app name and bundle ID). **Now:** since 2026-12-05 that file is a short router, and the rules live in `docs/references/non-negotiables.md` and `docs/references/architecture.md`.
- **Section 2.3, inside the template:** the title "Roku Remote", "`xcodebuild test` for app", "SSDPDiscoverer behind a capability check", and "Volume/Power keys ONLY". **Now:** the product is never called that; `xcodebuild test` cannot run on the owner's Mac (`docs/references/simulator-and-device-qa.md` section "App Unit Tests"); SSDP sits behind a static flag with no runtime check; mute is gated too. The template's commit types still stand (`docs/references/commands-and-tooling.md` section "Git and Tags").
- **Purpose line, section 3 cadence note, section 5 items 3 and 5:** phases run "strictly in order", every phase is tagged, and the Definition of Done lists are enforced. **Now:** the first website and the purchase work were built ahead of earlier phases' open boxes, `v0.1.0` was never created, and no Definition of Done box was ever ticked (`docs/references/status.md` section "Phase History"). The working agreement on phases still stands (`docs/references/non-negotiables.md` section "Working Agreement"): this bullet records what happened and waives nothing.
- **Section 2.1 tree comment and Phase 0 task 6:** CI runs "on every push" (task 6 says "on push"). **Now:** on pull requests and on pushes to `main`, with a third job for the website.
- **Phase 1 task 2:** the `ECPClient` method list gives `ip:` only to `deviceInfo` and `apps`, and has no `activeApp`. **Now:** every query and command method takes `ip:` and `activeApp(ip:)` exists.
- **Phase 1 task 4:** "Wrap in a capability check so it soft-fails". **Now:** the gate is the static `SSDPDiscoverer.isEnabled`, default `false`. Nothing detects the entitlement at run time.
- **Phase 1 task 5:** the coordinator "runs SSDP first (if available), falls back to / merges with subnet scan". **Now:** it starts all sources together, with no order and no fallback branch.
- **Phase 1 task 7 and Definition of Done:** coverage of 85% or more on RokuKit. **Now:** below the target and not enforced (`docs/references/status.md` section "Known Rough Edges").
- **Phase 2 task 5, Phase 3 tasks 2 and 7:** a circular d-pad and the VoiceOver label "Directional pad, up". **Now:** a swipe surface (`docs/references/app-ui.md` section "Remote and Input").
- **Phase 3 task 3:** haptics "medium for Select/Home". **Now:** Home gives the light tick and Back the medium one (`docs/references/app-ui.md` section "Design System").
- **Phase 5 title, Phase 6 task 6 and Definition of Done:** a "waitlist" and "email the waitlist". **Now:** there is no waitlist system (Phase 5 task 4 itself and `WEBSITE.md` section "What it is"), only a beta form that is not connected.
- **Phase 5 task 1 and Phase 6 task 4:** a GitHub Actions release workflow, "archived via CI". **Now:** the owner archives in Xcode and uploads through Organizer (`APP_STORE_CHECKLIST.md` section 7). No release workflow exists.
- **Phase 5 task 2 and Definition of Done:** 10 to 25 external testers are required. **Now:** external testers are optional (`APP_STORE_CHECKLIST.md` section 7).
- **Phase 5 task 4:** "Local-only Astro landing page". **Now:** published at getclicker.me by `.github/workflows/deploy-website.yml`.
- **Phase 5 task 5:** a file `privacy.html` that says "No data collected". **Now:** `website/src/pages/privacy.astro`, which also says that the website collects the beta email through Formspree and that Apple handles purchases.
- **Phase 5 task 6:** "Lighthouse ≥95". **Now:** nothing in the repo measures it and neither website document repeats the target. Whether it still applies is undecided.
- **Phase 5 and Phase 6 order:** pricing and the in-app purchase come after the TestFlight beta. **Now:** the checklist creates the products (section 6) before TestFlight (section 7) and tests purchases in sandbox there.
- **Phase 6 task 2:** 6.7 inch and 6.1 inch screenshots, the subtitle "The premium Roku remote. One price, forever.", keywords that repeat words from the name, and a description that stresses the one-time price. **Now:** 6.9 inch only, and the text in `APP_STORE_LISTING.md`, whose rules forbid "one price".
- **Phase 6 task 5:** the rejection playbook. **Now:** `APP_STORE_CHECKLIST.md` section 10 adds one case: if the weekly price is rejected under Guideline 3.1.2, fall back to the one-time model at commit `b93df83`.
- **Phase 7 item 1:** "Monitor only two things". **Now:** the checklist adds weekly subscription numbers (section 11).

## Website Docs

`WEBSITE.md` and `website/README.md`.

- **`WEBSITE.md` "Stack", `website/README.md` "Layout":** four pages (index, privacy, terms, 404). **Now:** five. `website/src/pages/support.astro` was added in commit `1c2f431`, and no design decision for it is recorded.
- **`WEBSITE.md` "Stack":** the beta form and the swipe animation are plain `<script>`. **Now:** only `Beta.astro` has a script. The hero animation is CSS.
- **`WEBSITE.md` "Legal pages" and "Open items", `website/README.md` "Still to wire":** the contact line is a TODO. **Now:** `support@getclicker.me` is on the privacy, terms and support pages.
- **`WEBSITE.md` "Open items":** `AppInfo.privacyPolicyURL` "still points at example.com". **Now:** it points at `https://getclicker.me/privacy`, and `AppInfo.termsURL` exists beside it.
- **`WEBSITE.md` "Open items":** the purchase flow "is built on the `feat/trial-unlock` branch". **Now:** merged into `main` (pull request #1, 2026-11-18).
- **`WEBSITE.md` "What it is" (three places), `website/README.md` "Deployment" (one place), the comment in `website/astro.config.mjs` (a single value):** where the domain is written. **Now:** the full list is in `docs/references/commands-and-tooling.md` section "Website Tooling".
- **`website/README.md` "Requirements", `engines` in `website/package.json`:** Node 20.3 or newer works. **Now:** the locked Astro version declares Node 22.12.0 or newer. Use Node 22 as `website/.nvmrc` says.
- **`WEBSITE.md` "Motion":** all motion is gated behind `prefers-reduced-motion`. **Now:** the `.btn` transition and its `:active` scale in `website/src/styles/global.css` are outside that media query.
- **`WEBSITE.md` "Round-3 decisions", eyebrow rule:** the footer claim that section labels are real ECP commands "must stay literally true". **Now:** the shared footer shows that claim on the privacy, terms, support and 404 pages too, where the same document prescribes plain labels.
- **`WEBSITE.md` "Round-2 decisions":** `og:image` and `og:url` are "parked". **Now:** done on 2026-08-27, as the same file's open items say.
- **`WEBSITE.md` "Stack", `website/README.md` "Deployment":** a deploy runs on pushes to `main` that touch `website/**`. **Now:** also on a change to the workflow file and on a manual run.
- **`WEBSITE.md` "Open items":** the one-time GitHub Pages setup and the DNS records are unticked while both documents call the site live, and the beta form still tells visitors that "this local build isn't connected yet". **Now:** the repo cannot show whether Pages and DNS are set up. Ask the owner before relying on either statement.
- **`WEBSITE.md` "Open items" against `APP_STORE_CHECKLIST.md` sections 8 and 11:** at launch the first swaps the status chip for the badge and connects the form; the second replaces the form with the badge. **Now:** undecided (`docs/references/status.md` section "Open Blockers").

## Release Docs

`APP_STORE_CHECKLIST.md` and `APP_STORE_LISTING.md`.

- **Checklist header:** "Last updated 2026-11-15". **Now:** it holds entries dated 2026-11-17 and was last committed that day (`b7a7d8f`).
- **Checklist section 1:** "Push the branch, open a PR, merge into `main` with CI green" is unticked. **Now:** done. Pull request #1 was merged on 2026-11-18 (`b2ac54e`).
- **Checklist section 1:** three test classes are named. **Now:** there is a fourth, `PlanCopyTests`, in `App/ClickerTests/EntitlementPolicyTests.swift`.
- **Checklist section 2:** "XcodeGen picks it up as a resource" and "regenerating the project keeps signing". **Now:** XcodeGen is not installed on the owner's Mac and the project is edited by hand (`docs/references/commands-and-tooling.md` section "Xcode Project and XcodeGen").
- **Checklist section 2:** the SSDP flag is at `SSDPDiscoverer.swift:12`. **Now:** the line number is off. The flag is `SSDPDiscoverer.isEnabled`.
- **Checklist section 3:** layout checks ran on an iPhone SE (3rd generation) simulator. **Now:** no iPhone SE simulator is installed on the owner's Mac (`xcrun simctl list devices available`, 2026-12-05).
- **Checklist sections 6 and 9:** a "go-to-market doc" decided the Mexico price and the Spanish listing. **Now:** no such document is in the repo.
- **Checklist section 9:** the subtitle ideas "Swipe to control your TV" and "No ads. No account.". **Now:** `APP_STORE_LISTING.md` gives a different subtitle and other alternates, and the checklist itself says to paste from the listing. The final choice is the owner's.
- **Listing "URLs":** the support page and the plan terms "go live when the branch merges to `main`". **Now:** the branch is merged. Whether the live site serves them was not checked.

## App and Package Docs

`README.md`, `App/XCODE_SETUP.md`, `.github/workflows/ci.yml`, and comments in `App/` and `RokuKit/`.

- **`README.md` introduction:** "One-time purchase". **Now:** weekly subscription or lifetime unlock.
- **`README.md` "Structure":** RokuKit is "fully unit-tested"; the roadmap is the "authoritative project spec" to be worked "strictly in order"; "see `App/XCODE_SETUP.md` to create the Xcode project". **Now:** some public API has no test (`docs/references/status.md` section "Known Rough Edges"); authority follows "Precedence" above; the project is already committed.
- **`README.md` "Development":** lists no command for the app. **Now:** see `docs/references/commands-and-tooling.md` section "Daily Commands".
- **`App/XCODE_SETUP.md`, the whole file:** the project "must be created in Xcode", needs no tests, and gets its Local Network key in Xcode's Info tab. **Now:** `App/Clicker.xcodeproj` has been committed since `61dd233`, is described by `App/project.yml`, has a `ClickerTests` target, and the key is in `App/Support/Info.plist`. Do not follow this file.
- **`.github/workflows/ci.yml`, app job:** the fallback message says the project is "not created yet" and points to `App/XCODE_SETUP.md`. **Now:** the project exists. The branch only hides a missing project.
- **`.github/workflows/ci.yml`, coverage step name:** it states the 85% target. **Now:** the step reports and never fails.
- **`SSDPDiscoverer.swift` header:** "Primary discovery" and "`DiscoveryCoordinator` falls through to `SubnetScanner`". **`SubnetScanner.swift` header:** "Fallback discovery" and "worst case ~10s for a /24". **Now:** the sources run together, SSDP is off, and larger subnets are scanned too.
- **Comments that cite `CLAUDE.md`:** `ECPClient.swift` ("2s timeout ... per CLAUDE.md"), `SSDPDiscoverer.swift` ("4s per CLAUDE.md") and `RemoteControlView.swift` (the mute comment). **Now:** those rules are in `docs/references/architecture.md` section "Key Numbers" and `docs/references/non-negotiables.md` section "Non-Negotiables".
- **`AppState.swift` header:** "Views never touch RokuKit networking directly". **Now:** `ChannelIconView` passes the client to `IconCache` (`docs/references/status.md` section "Known Rough Edges"). The comment restates rule 4 in `docs/references/non-negotiables.md` section "Non-Negotiables", which still stands: the icon path is a breach to fix, not a precedent.
- **`Haptics.swift` header:** "medium for Select/Home". **Now:** Home is light (`docs/references/app-ui.md` section "Design System").
- **`ButtonStyles.swift`:** `RemoteKeyStyle` is described as the circular remote key. **Now:** nothing uses it.
- **`RemoteView.swift`:** an empty file that says it is safe to delete. **Now:** still tracked and still in the project.
- **`RokuKit.swift`:** the version is "bumped at phase boundaries alongside git tags". **Now:** the constant is `"0.1.0"` and the tags went on to `v0.3.0`.
- **`RokuKitTests.swift`:** a placeholder to be "replaced by real ECP/discovery tests in Phase 1". **Now:** the real tests were added beside it and it still runs.
- **`MockURLProtocol.swift`:** the handler is "set in test setUp; cleared in tearDown". **Now:** `setUp` and `tearDown` both call `reset()` and each test sets the handler itself.
