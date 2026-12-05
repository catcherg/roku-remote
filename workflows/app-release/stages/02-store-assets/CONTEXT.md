# Stage 02: Store Assets (`02-store-assets`)

Get everything App Store Connect will ask for ready to paste or upload: product definitions, listing text, screenshots, review notes, and the public URLs.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 01 handoff | `../01-preflight/output/[release-slug]-preflight.md` | Full file | Decisions taken and items still open |
| Release steps | `../../../../APP_STORE_CHECKLIST.md` | Sections 6, 8, and 9 | In-app purchases, website and URLs, product page metadata |
| Store area router | `../../../../AppStore/CONTEXT.md` | Full file | Listing and screenshot process and audit |
| Purchases | `../../../../docs/references/purchases.md` | Purchase Model, Paywall Requirements | Identifiers and terms that must match the code exactly |
| Website router | `../../../../website/CONTEXT.md` | Full file (only if a URL or page must change) | Support, privacy, and terms pages |

## Process

1. Compare the product identifiers, types, and trial in checklist section 6 with the code and the `.storekit` file; report any mismatch before anything is entered in App Store Connect.
2. Bring `APP_STORE_LISTING.md` up to date for both locales, following the store area router.
3. Compose the screenshots that have raw captures; list the captures still missing and who can take them.
4. Check that the support, privacy, and terms URLs named in the listing exist as pages in `website/src/pages/`.
5. Complete the App Review notes and mark every placeholder that only the owner can fill.
6. Write `output/[release-slug]-assets.md` and pause at Checkpoint 1.
7. Record what the owner approved, the prices set, and what was entered in App Store Connect in the same file.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Final text for both locales, the screenshot set, the product table, remaining placeholders | Approve the text and images, set prices, and enter the products and metadata in App Store Connect |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Identifiers match | Product identifiers and types are identical in code, the `.storekit` file, the checklist, and the listing |
| Listing rules | Every field is within its limit and follows the rules at the top of `APP_STORE_LISTING.md` |
| Brand | No Roku logo or trade dress in text or images; the name keeps the "Remote for Roku" nominative form |
| URLs | Every URL in the listing maps to a page that exists in `website/src/pages/` |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Assets handoff | `output/[release-slug]-assets.md` | Product table, text status per locale, screenshot status, placeholders left for the owner, what the owner approved and entered |
