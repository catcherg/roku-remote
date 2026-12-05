# Landing Site (`website/`)

Static Astro site for Clicker: the landing page plus privacy, terms, support, and 404 pages, published to GitHub Pages.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Decision record | `../WEBSITE.md` | The section matching the change ("Stack", "Design", "Page structure (index)", "Business model", "Beta email form", "Legal pages", "Assets", the decision rounds, "Open items / blockers carried forward") | Settled decisions (do not reopen them silently) and the site's open checkboxes |
| Run guide | `README.md` | "Commands", "Layout" | Commands after `cd website`, folder layout |
| Release steps | `../APP_STORE_CHECKLIST.md` | "8. Website / URLs (getclicker.me)" (only when the support, privacy, or terms page changes) | The URLs the store listing depends on |
| Stale statements | `../docs/references/spec-drift.md` | Website Docs | Where `WEBSITE.md` and `README.md` lag behind the code |
| Tooling | `../docs/references/commands-and-tooling.md` | Website Tooling, CI and Deploy | Node version, deploy triggers, where the domain is written |
| Brand rules | `../docs/references/non-negotiables.md` | Non-Negotiables | Trademark limits, no accounts, no trackers |

## Process

1. Read the `WEBSITE.md` section that covers the change before editing anything visual or any copy.
2. Edit routes in `src/pages/`, index sections in `src/components/`, and the shared head, nav, and footer in `src/layouts/Base.astro`; only tokens and shared utilities belong in `src/styles/global.css`.
3. Keep pricing copy in step with the app's plans and the Terms page; re-render `public/og-image.png` whenever the hero pricing line changes (the card's source markup is not in the repo: ask the owner for it).
4. Run `npm run build --prefix website` from the repo root (`npm run dev --prefix website` to look at it).
5. If the change makes a statement in `WEBSITE.md` untrue, update that section, or list the sentence in `spec-drift.md` ("Website Docs").
6. Remember that a merge to `main` touching `website/**` publishes the site.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Scope | No accounts, database, analytics, trackers, cookies, or CDN assets added |
| Copy rules | Nothing says "no subscriptions" or "one price"; no dollar amount on the site |
| Brand | No Roku logo or trade dress; the non-affiliation line is still in the footer |
| Build | `npm run build --prefix website` succeeds |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Pages and sections | `src/pages/`, `src/components/`, `src/layouts/` | Astro |
| Styles | `src/styles/global.css` and scoped component styles | CSS |
| Static assets | `public/`, `src/assets/` | Fonts, images, `CNAME`, `robots.txt` |
