# Store Assets (`AppStore/`)

App Store screenshots and the script that composes them. The listing text and the release steps live in two root documents that this folder works from.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Listing text | `../APP_STORE_LISTING.md` | The block being edited ("English (U.S.)", "Spanish (Mexico)", "In-app purchase names", "App Review notes", "Screenshots") | Paste-ready fields with Apple's limits, and the rules at the top of the file |
| Release steps | `../APP_STORE_CHECKLIST.md` | "9. Product page metadata" | What the store page still needs |
| Screenshot tooling | `../docs/references/commands-and-tooling.md` | Screenshot Pipeline | How the composer runs and what it overwrites |
| Capture rules | `../docs/references/simulator-and-device-qa.md` | Simulator Rules | One simulator at a time when capturing |
| Brand rules | `../docs/references/non-negotiables.md` | Non-Negotiables | Trademark and trade dress limits |
| Stale statements | `../docs/references/spec-drift.md` | Roadmap (the Phase 6 bullets), Release Docs | Roadmap store guidance that no longer applies; where the checklist and listing lag |

## Process

1. Edit listing text in `APP_STORE_LISTING.md`, keeping each field inside the limit in its heading and following the rules listed at the top of that file.
2. If a number in the app changes (free presses, trial length, plan names), change the listing in the same commit.
3. For a screenshot, save the raw capture as `raw/<name>.png`, then run `python3 AppStore/compose_screenshots.py` from the repo root.
4. Look at every composed image in `screenshots/<locale>/` before committing, and update the table in the listing's "Screenshots" section.
5. Tick a box in `APP_STORE_CHECKLIST.md` only when the item is really done.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Field limits | Every edited field is within the limit named in its heading |
| Copy rules | No "one price", "no subscription", dollar amounts, or Roku logos |
| Both locales | A change to the English text has its Spanish counterpart updated or flagged |
| Screenshots | Each composed PNG is 1320 x 2868 and shows nothing the owner has not approved |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Raw captures | `raw/<name>.png` | PNG, 1320 x 2868, dark |
| Composed screenshots | `screenshots/<locale>/NN-<name>.png` | PNG, 1320 x 2868 |
| Listing text | `../APP_STORE_LISTING.md` | Markdown |
