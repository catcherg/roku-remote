# Commands and Tooling

Canonical reference for every command the repo documents, the hand-maintained Xcode project, website tooling, the App Store screenshot script, CI and deploy, and git and tag practice. All facts were re-read from the repo on 2026-12-05.

## Daily Commands

```bash
cd RokuKit && swift build                          # build the package (CI step)
cd RokuKit && swift test                           # unit tests on the Mac; the live tests skip themselves
cd RokuKit && swift test --enable-code-coverage    # tests as CI runs them, with coverage data
cd RokuKit && ROKU_TEST_IP=<roku-ip> swift test --filter LiveSmokeTests   # real Roku on the LAN; add ROKU_SMOKE_FULL=1 to send visible commands
xcodebuild build -project App/Clicker.xcodeproj -scheme Clicker -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO   # app build as CI runs it
xcodebuild build -project App/Clicker.xcodeproj -scheme Clicker -configuration Release -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO   # Release configuration for the simulator; CI does not build it
npm install --prefix website                       # once after cloning
npm run dev --prefix website                       # dev server at http://localhost:4321
npm run build --prefix website                     # production build into website/dist
npm run preview --prefix website                   # serve the built site
```

- **Where to run:** `xcodebuild` and the `npm ... --prefix website` forms run from the repo root. `website/README.md` says to drop `--prefix website` after `cd website`.
- **Release configuration:** the CI line builds Debug, which compiles everything, including the code inside `#if DEBUG`. The Release line leaves that code out, so only it catches shipping code or a preview that uses a Debug-only symbol. Run it after a change to purchase code, previews or anything Debug-only. It succeeded on 2026-12-05.
- **App unit tests:** neither build line compiles `ClickerTests`, and `xcodebuild test` does not work on the owner's Mac. Read `docs/references/simulator-and-device-qa.md` section "App Unit Tests" before trying.
- **Live smoke tests:** what they send to the TV and the run that is still owed are in `docs/references/simulator-and-device-qa.md` section "Physical Roku Checks".
- **Coverage report:** after the coverage test run, the `rokukit` job in `.github/workflows/ci.yml` runs `xcrun llvm-cov report` on the test binary with `-instr-profile "$BIN/codecov/default.profdata"` and `-ignore-filename-regex "Tests|\.build"`. Copy that step instead of retyping it. It pipes through `tee coverage.txt`, so a local run leaves `RokuKit/coverage.txt`, which `.gitignore` does not cover. Do not commit it.
- **No lint or format command exists:** the repo tracks no SwiftLint, SwiftFormat, ESLint or Prettier config, no Makefile and no shell script.

## Xcode Project and XcodeGen

- **Two files describe one project:** `App/project.yml` is an XcodeGen spec. `App/Clicker.xcodeproj` is committed (first generated in commit `61dd233`, 2026-07-14). CI and `xcodebuild` read only the `.xcodeproj`. No tracked script or workflow runs XcodeGen.
- **XcodeGen is not installed:** on 2026-12-05 `xcodegen` is not on PATH on the owner's Mac. Never install it without asking the user. Until then, every project change is made by hand in both files so that they keep agreeing.
- **Adding a file under `App/Clicker/` or `App/ClickerTests/`:** `App/project.yml` lists those two folders as `sources`, so it needs no edit. `App/Clicker.xcodeproj/project.pbxproj` needs four:

| Section of `project.pbxproj` | Add (delete all four to remove a file) |
|------------------------------|----------------------------------------|
| `PBXFileReference` | An entry with a new id, `path = <File>.swift` and `sourceTree = "<group>"` |
| `PBXBuildFile` | An entry with a second new id whose `fileRef` is the first id |
| `PBXGroup` | The file reference id in `children` of the group for the file's folder |
| `PBXSourcesBuildPhase` | The build file id in `files` of the `Sources` phase of `Clicker` or `ClickerTests` |

- **Ids:** every object id is 24 hexadecimal characters and must be unique in the file. The sections are not fully sorted: entries added on 2026-11-14 (purchase files, tests, the `.storekit` file) sit after the older block that is sorted by id, and the `PrivacyInfo.xcprivacy` entries added on 2026-11-15 sit inside that block out of id order.
- **Groups mirror folders:** `Clicker/App`, `Clicker/DesignSystem`, `Clicker/Features/<Feature>`, `ClickerTests`, `Support`. A new folder needs a new `PBXGroup` object, listed in its parent's `children`.
- **Resources:** a resource goes in a `PBXResourcesBuildPhase` instead of `Sources`. `Clicker` bundles `Assets.xcassets` and `PrivacyInfo.xcprivacy`. `ClickerTests` bundles `Support/Clicker.storekit`, which sits outside both source folders and is therefore also listed by path in `App/project.yml` with `buildPhase: resources`.
- **Build settings:** a setting under `settings.base` in `App/project.yml` appears in both the Debug and the Release `XCBuildConfiguration` of that target. Change all three places. `DEVELOPMENT_TEAM`, `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` are in both files (signing team added to the spec in commit `7820846`, 2026-11-15).
- **Scheme:** `schemes:` in `App/project.yml` mirrors `App/Clicker.xcodeproj/xcshareddata/xcschemes/Clicker.xcscheme` (launch arguments, the StoreKit configuration on the Run action, the test target). Change both.
- **Info.plist:** `App/Support/Info.plist` and `info.properties` in the spec are a third pair. See `docs/references/app-ui.md` section "Project Settings".
- **Only in the pbxproj, with no line in the spec:** `CODE_SIGN_IDENTITY`, `LD_RUNPATH_SEARCH_PATHS`, `SDKROOT`, `TEST_HOST` and `BUNDLE_LOADER` for `ClickerTests`, and the project-level Debug and Release configurations, except `IPHONEOS_DEPLOYMENT_TARGET`, which the spec sets as `options.deploymentTarget`. Those hold `SWIFT_ACTIVE_COMPILATION_CONDITIONS = DEBUG` (Debug only, the one place `DEBUG` is defined for Swift), `ENABLE_TESTABILITY = YES` (Debug only) and a project-level `SWIFT_VERSION = 5.0` that both targets override. The groups also hold eight `.gitkeep` references that belong to no build phase.
- **Leftover file:** `App/Clicker/Features/Remote/RemoteView.swift` is comment-only and says it is safe to delete. It is still in all four pbxproj places.
- **Checks after a hand edit:** run these, then the app build from "Daily Commands".

```bash
plutil -lint App/Clicker.xcodeproj/project.pbxproj    # prints "...project.pbxproj: OK"
xcodebuild -list -project App/Clicker.xcodeproj       # targets Clicker and ClickerTests; schemes Clicker and RokuKit
```

- **Expected output:** both commands gave exactly that on 2026-12-05, with configurations Debug and Release. `Clicker` is the only scheme stored in the repo.
- **Stale instructions:** `App/XCODE_SETUP.md` and the "regenerate the project" wording in `APP_STORE_CHECKLIST.md` section 2 do not match this. See `docs/references/spec-drift.md`.

## Website Tooling

- **Node:** `website/.nvmrc` says `22`, and both workflows install Node from that file. The `astro` 7.2.4 entry in `website/package-lock.json` declares `node >=22.12.0`. `website/package.json` and `website/README.md` still name 20.3 as the floor: see `docs/references/spec-drift.md` section "Website Docs".
- **Dependencies:** `astro` and `@astrojs/sitemap`, nothing else. `website/package-lock.json` is committed and CI installs with `npm ci`.
- **npm scripts:** `dev` (`astro dev`), `build` (`astro build`), `preview` (`astro preview`). There is no test, lint, check or format script.
- **Ignored output:** `website/.gitignore` covers `node_modules/`, `dist/` and `.astro/`.
- **Dev server config:** `.claude/launch.json` has one configuration, `website`, that runs `npm run dev --prefix website` on port 4321. There is none for the iOS app.
- **Where the domain is written:** `site` in `website/astro.config.mjs`, `website/public/CNAME`, and the `Sitemap:` line in `website/public/robots.txt`. Canonical URLs, OpenGraph URLs and the sitemap derive from `site`. Never delete `website/public/CNAME`: it carries the domain through each deploy.
- **Domain copies outside those three:** the contact address in `website/src/pages/privacy.astro`, `terms.astro` and `support.astro`; `AppInfo.privacyPolicyURL` and `AppInfo.termsURL` in `App/Clicker/DesignSystem/Theme.swift`; the "URLs" table and both descriptions in `APP_STORE_LISTING.md`. Prose and comments name it too: `README.md`, `website/README.md`, `WEBSITE.md`, `APP_STORE_CHECKLIST.md` and the header of `.github/workflows/deploy-website.yml`.
- **Form endpoint:** the constant `FORMSPREE_ENDPOINT` in the script of `website/src/components/Beta.astro`. Its value is `"TODO_FORMSPREE_ENDPOINT"`. While the value starts with `TODO`, the submit handler shows an info message and sends nothing. Live state: `docs/references/status.md` section "Open Blockers".
- **Deploy trigger:** see "CI and Deploy".
- **Decisions and screenshot recapture steps:** `WEBSITE.md` (sections "Assets" and "Round-3 decisions").

## Screenshot Pipeline

- **Run:** `python3 AppStore/compose_screenshots.py`. It takes no arguments and reads no environment variables. Paths resolve from the script's own location.
- **Reads:** `AppStore/raw/<name>.png` for the names `remote`, `keyboard`, `channels` and `privacy` (1320 x 2868 dark-mode captures), and the font `website/public/fonts/archivo-latin-wdth.woff2`.
- **Writes:** `AppStore/screenshots/<locale>/NN-<name>.png` for `en-US` and `es-MX`. `NN` is the shot's position in the `SHOTS` list, so numbers do not shift when a capture is missing.
- **Needs:** Python 3 (standard library only) and Google Chrome at `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. The path is hard-coded and the script exits with a message when Chrome is absent. Chrome is present on the owner's Mac on 2026-12-05.
- **It overwrites tracked files:** every PNG under `AppStore/` is in git, and each run rewrites every output whose raw capture exists. Never run it during a read-only task.
- **Missing captures are skipped:** on 2026-12-05 `AppStore/raw/` holds `remote.png` and `privacy.png`, so the outputs are `01-remote.png` and `04-privacy.png` per locale. All six PNGs measure 1320 x 2868.
- **No size check:** the script does not validate a capture and scales it into a fixed 1030 x 2238 box. Capture only on the device its header names, the iPhone 17 Pro Max simulator.
- **Silent failures:** Chrome's output is discarded and the call uses `check=True`, so a failed render raises `CalledProcessError` without a Chrome message.
- **Captions live twice:** in `SHOTS` (with `|` for a line break and `[ ]` for the teal key) and in the table of `APP_STORE_LISTING.md` section "Screenshots". Change both.
- **Capture commands, from the script header:**

```bash
xcrun simctl ui <udid> appearance dark
xcrun simctl status_bar <udid> override --time "9:41" --batteryState charged --batteryLevel 100 --wifiBars 3
xcrun simctl io <udid> screenshot AppStore/raw/<name>.png    # relative path: run from the repo root
```

- **Before booting a simulator:** `docs/references/simulator-and-device-qa.md` section "Simulator Rules". The channel-grid capture needs a real Roku, because its icons come from the device.

## CI and Deploy

| Workflow and job | Triggered by | Does | Does not |
|------------------|--------------|------|----------|
| `ci.yml` / `rokukit` | Every pull request and every push to `main` | `swift build`, `swift test --enable-code-coverage`, coverage report | Fail on low coverage; run the live smoke tests |
| `ci.yml` / `app` | Same | The `xcodebuild build` line from "Daily Commands" | Run `ClickerTests`; sign |
| `ci.yml` / `website` | Same, with no path filter | `npm ci`, `npm run build` in `website/` | Deploy |
| `deploy-website.yml` / `build`, `deploy` | Push to `main` that touches `website/**` or the workflow file; manual `workflow_dispatch` | `npm ci`, `npm run build`, upload `website/dist`, publish to GitHub Pages | Run on pull requests |

- **App tests never run in CI:** the scheme builds `ClickerTests` for the test action only, and no job calls `xcodebuild test`.
- **The app job can pass without building:** its step is wrapped in `if [ -d "App/Clicker.xcodeproj" ]`. If that folder is renamed or missing, the job prints a notice and stays green.
- **Coverage is reported, not enforced:** the step prints `Line coverage` and writes it to the job summary. Nothing compares it with the target, whose value is in `docs/references/architecture.md` section "Key Numbers".
- **Merging can publish the site:** any push to `main` that changes a file under `website/` deploys it. A change to `WEBSITE.md` alone does not, because that file is at the repo root.
- **Deploys queue:** the `pages` concurrency group has `cancel-in-progress: false`.
- **Pages setup lives outside the repo:** the workflow header says Settings, Pages, Source "GitHub Actions", the custom domain, and "Enforce HTTPS" are set once by hand.
- **No release workflow:** `.github/workflows/` holds only these two files. `APP_STORE_CHECKLIST.md` section 7 has the build archived in Xcode and uploaded through Organizer.

## Git and Tags

- **Commit style:** Conventional Commits, `type(scope): subject`. The project rule has named the types `feat`, `fix`, `test` and `chore` since the first commit. The history also uses `docs` and `refactor`, has one `polish` (not a standard type) and no `test` commit yet. Scopes in the history: `web`, `app`, `purchase`, `remote`, `store`. Some commits have no scope.
- **Breaking changes:** `!` after the scope (`c400b39`, `4a553ff`). `4a553ff` also has a `BREAKING CHANGE:` footer.
- **Bodies record what was not verified:** `4a553ff`, `8ef0033` and `b7a7d8f` each say which tests or hardware checks were not run. Keep doing that.
- **Tags that exist:** `v0.0.1` (`406bd2a`), `v0.2.0` (`a5dea1f`), `v0.3.0` (`45f0fc4`), `web-v0.1` (`9970540`), `web-v0.2` (`5084f73`). All five are lightweight. There is no `v0.1.0`.
- **Tag patterns:** `vMAJOR.MINOR.PATCH` marks an app phase boundary (roadmap section 5 asks for a commit and a tag at each one). `web-v0.1` and `web-v0.2` mark early commits of the first website; `WEBSITE.md` cites them as where the deleted `WEBSITE_FRAMEWORK.md` can still be found.
- **Tags still owed:** `APP_STORE_CHECKLIST.md` asks for `v0.4.0` (section 3), `v0.9.0` (section 7) and `v1.0.0` on `main` (section 11).
- **Default branch:** `main`. The checklist merges work through a pull request with CI green.
- **Local `main` can be stale:** on 2026-12-05 it is 12 commits behind `origin/main`. Compare against `origin/main`. Current branch facts: `docs/references/status.md` section "Current Snapshot".
- **Tool refs:** `git log --all` also lists checkpoint commits under `refs/t3/` (subject `t3 checkpoint ...`, seen 2026-12-05). They are not project history. Use `git log --branches --remotes --tags`.
- **Ignored paths:** `.gitignore` covers `build/`, `DerivedData/`, `xcuserdata/`, `.build/`, `.swiftpm/` and `Package.resolved`. The rule about signing files is in `docs/references/non-negotiables.md` section "Working Agreement".
