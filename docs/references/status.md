# Status

Canonical home for what is done, open and blocked right now, and for the history of each roadmap phase. Update "Current Snapshot" at the end of every task. Tick boxes in `ROKU_REMOTE_PROJECT_ROADMAP.md`, `APP_STORE_CHECKLIST.md` or `WEBSITE.md`, not here: this file summarises them and never replaces them.

## Current Snapshot

Facts as of 2026-12-05.

| Item | State |
|------|-------|
| Current phase | Before release. Roadmap Phases 0 to 3 are delivered in code. Phase 4 hardening is done in the simulator only. Phase 5 has the website published but no TestFlight beta and no working email capture. Phase 6 is in preparation: purchase code, store text and 2 of 4 screenshots exist. Release work follows `APP_STORE_CHECKLIST.md`, where 13 boxes are ticked and 63 are open. |
| Repo contents | RokuKit with 67 tests (4 live tests skip without a Roku). The app at version 1.0.0, build 1, with the weekly plus lifetime purchase flow. The Astro website with index, privacy, terms, support and 404 pages. Store text for `en-US` and `es-MX`. Agent context in the ICM layout, added 2026-12-05 (`docs/references/icm-conventions.md`). |
| Branches and tags | `origin/main` is at merge commit `b2ac54e` (pull request #1, merged 2026-11-18) and holds all product work. `feat/trial-unlock` (`b7a7d8f`) is fully merged and still exists locally and on origin. Local `main` (`e45ecb6`) is 12 commits behind `origin/main` and can fast-forward. Tags: `docs/references/commands-and-tooling.md` section "Git and Tags". |
| Next step | Owner: start checklist section 4 (it takes days to clear), settle the two open decisions in section 2, then run the hardware checks in sections 2 and 3. Agent: the items under "Known Rough Edges" need no hardware. |

## Open Blockers

Each item stops a release or stops verification. The checklist has the full steps: do not copy them here.

Only the owner can do these:

- [ ] Apple business setup: membership, Paid Applications Agreement, banking and tax forms, Small Business Program, EU trader status (`APP_STORE_CHECKLIST.md` section 4, 0 of 5 done). No in-app purchase loads anywhere, sandbox included, until the agreement is active.
- [ ] App Store Connect app record and bundle ID registration (section 5, 0 of 4).
- [ ] In-app purchase products created in App Store Connect to match the code exactly (section 6, 0 of 8). Identifiers: `docs/references/purchases.md` section "Purchase Model".
- [ ] Archive, upload, and sandbox purchase tests on a real device (section 7, 0 of 14).
- [ ] Product page metadata entered in both languages (section 9, 0 of 12), then submission and launch (sections 10 and 11, 0 of 11).
- [ ] Release build checked on a real iPhone (section 2).
- [ ] Phase 4 test matrix on a real Roku (section 3). No result of any physical Roku test is recorded in the repo, including the Phase 1 and Phase 2 smoke tests.
- [ ] Email forwarding for `support@getclicker.me`, which three website pages already publish (section 8).
- [ ] Unlisted demo video for the App Review notes: the link in `APP_STORE_LISTING.md` section "App Review notes" is still a placeholder.
- [ ] A native speaker has not yet read the Spanish store text (`APP_STORE_LISTING.md` section "Spanish (Mexico)").

Undecided, and the checklist records the question:

- [ ] What a failed subscription renewal does (section 2). Current behaviour: `docs/references/purchases.md` section "Entitlement and Gating".
- [ ] Multicast entitlement: the repo does not say whether Apple approved the request (section 2). No `.entitlements` file exists and SSDP stays off until this is answered.
- [ ] Beta form: connect it to Formspree, or skip the external beta and replace the form with the App Store badge at launch (section 8). `FORMSPREE_ENDPOINT` in `website/src/components/Beta.astro` still has its `TODO` value, so the form sends nothing.
- [ ] Permanent domain: getclicker.me is a temporary revival (`WEBSITE.md` section "Open items / blockers carried forward").
- [ ] Prices to set in App Store Connect (section 6 gives the local test values "or your choice").

Verification that cannot run today:

- [ ] App unit tests: `xcodebuild test` cannot start its test runner on the owner's Mac (section 1). The logic tests were last reported passing in commit `4a553ff` (2026-11-14), and commit `8ef0033` (2026-11-17) changed app code and says they were not run. No run of the StoreKit integration tests is recorded. See `docs/references/simulator-and-device-qa.md` section "App Unit Tests".
- [ ] CI builds the app but runs none of its tests (`docs/references/commands-and-tooling.md` section "CI and Deploy").
- [ ] Screenshots: `02-keyboard.png` and `03-channels.png` are missing in both locales. The channel grid capture needs a real Roku. The keyboard capture needs the app connected to a Roku or a stand-in (`docs/references/simulator-and-device-qa.md` section "Simulator Rules").

## Known Rough Edges

Verified in code on 2026-12-05. None blocks a build.

- **Untested RokuKit public API:** `ECPClient.activeApp(ip:)`, `ECPKey.requiresTV`, `ConsecutiveFailureTracker.reset()`, the `ECPError.invalidURL` and `ECPError.invalidResponse` cases, the enabled path of `SSDPDiscoverer.discover()`, and `DiscoveryCoordinator.init(client:scanner:ssdp:)`. This breaks the test rule in `docs/references/non-negotiables.md` section "Working Agreement".
- **Coverage below target:** RokuKit line coverage measured locally on 2026-12-05 is 79.26% (target in `docs/references/architecture.md` section "Key Numbers"). The lowest files are `ECPKey.swift` (0%) and `SSDPDiscoverer.swift` (36.92%).
- **Public API with no caller:** `ECPClient.activeApp(ip:)` and `ECPKey.requiresTV` are used nowhere in the repo.
- **Dead app code:** `App/Clicker/Features/Remote/RemoteView.swift` holds only a comment saying it is safe to delete, and is still in the Xcode project. `RemoteKeyStyle` in `App/Clicker/DesignSystem/ButtonStyles.swift` has no call site.
- **Placeholder test:** `RokuKit/Tests/RokuKitTests/RokuKitTests.swift` still calls itself a placeholder to be replaced in Phase 1.
- **Leftover `.gitkeep` files:** four under `RokuKit/Sources/RokuKit/` and eight under `App/Clicker/` sit in folders that now hold real files.
- **Package version constant:** `RokuKit.version` is `"0.1.0"`. Its comment says it is bumped at phase boundaries, and the latest phase tag is `v0.3.0`.
- **Duplicated disclaimer:** `App/Clicker/Features/Help/HelpView.swift` hard-codes the sentence that `AppInfo.disclaimer` already holds. The two match today.
- **Icon requests skip the command path:** `ChannelIconView` passes `app.client` to `IconCache`, so an icon request gets no failure counting and no Limited mode handling. This breaks rule 4 in `docs/references/non-negotiables.md` section "Non-Negotiables".
- **No permission check:** the app does not detect a denied Local Network permission. It offers the Settings deep link when a scan finds nothing.
- **App icon variants:** the asset catalog has one 1024 x 1024 image and no dark or tinted variant (roadmap Phase 3, task 6).
- **SSDP switch has no home:** nothing in the app sets `SSDPDiscoverer.isEnabled`, and the enabled socket path has never been exercised by a test.
- **Sessions pile up:** each scan creates new `URLSession` objects that are never invalidated (`docs/references/rokukit-and-ecp.md` section "ECP Client").
- **CI can pass without building the app:** see `docs/references/commands-and-tooling.md` section "CI and Deploy".
- **Coverage report leaves a file:** running the CI coverage step locally writes `RokuKit/coverage.txt`, which `.gitignore` does not cover.
- **Stale documents:** `README.md`, `App/XCODE_SETUP.md`, `website/README.md` and parts of the roadmap, `WEBSITE.md` and the checklist no longer match the repo. The list is `docs/references/spec-drift.md`.

## Phase History

The 22 Definition of Done boxes in the roadmap were never ticked, including those for work that is finished. Whether to tick them after the fact is undecided. The evidence below is from commits and tags.

- **Phase 0, foundation:** skeleton in commit `406bd2a` (2026-07-13, tag `v0.0.1`), Xcode project in `61dd233`, CI green on the skeleton. Developer enrollment and the entitlement request are not recorded anywhere in the repo. A real Roku was on the owner's network by 2026-08-19: the website screenshots were captured against it (`WEBSITE.md` section "Assets", commit `c400b39`).
- **Phase 1, RokuKit:** commit `9059564` (2026-07-14). Tests pass in CI. Coverage is under the target, no hardware smoke test result is recorded, and the tag `v0.1.0` was never created.
- **Phase 2, functional app:** commit `a5dea1f` (2026-07-15, tag `v0.2.0`). The happy path on a physical device and the failure paths have no recorded run.
- **Phase 3, polish:** commit `45f0fc4` (2026-07-15, tag `v0.3.0`). After the tag the remote was rebuilt as a swipe surface (`4b36252`, `e8a2833` on 2026-07-16; `d8127c1`, `4a20f21` on 2026-08-19). No VoiceOver pass or outside opinion is recorded.
- **Phase 4, hardening:** partly done. Commit `8ef0033` (2026-11-17) fixed small-screen layouts, held-key release and button contrast after simulator checks against a stand-in Roku. The matrix on a real Roku, the Instruments pass and the tag `v0.4.0` are open.
- **Phase 5, beta and website:** the first website (Vite and Supabase, with accounts and a waitlist) was built on 2026-07-14, tagged `web-v0.1` and `web-v0.2`, and deleted on 2026-08-19. The Astro site replaced it in `c400b39` (2026-08-19) and was published on getclicker.me in `e45ecb6` (2026-08-27). The support page and contact address came in `1c2f431` (2026-11-15). There is no TestFlight build, no tester, no working email capture and no tag `v0.9.0`.
- **Phase 6, launch:** purchase work on 2026-11-14: `4c9326c` (timed free trial and one-time unlock), `b93df83` (Release build fix, and the fallback point for the one-time model), `4a553ff` (weekly subscription plus lifetime unlock). Release preparation on 2026-11-15 and 2026-11-17: checklist (`9a34d64`, `b3f4eb2`, `df6fe0a`), privacy manifest and version 1.0.0 (`7820846`), website pricing copy (`38edc77`), store text and first screenshots (`b7a7d8f`). Nothing has been done in App Store Connect according to the checklist.
- **Phase 7, operations:** not started. The app is not released.
- **Merge:** pull request #1 merged `feat/trial-unlock` into `main` on 2026-11-18 (`b2ac54e`).
- **Agent context:** rules moved from a single root file into `docs/references/` on 2026-12-05.
