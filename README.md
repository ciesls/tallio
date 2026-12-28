# Tallio — shared expenses for two

Public product and support website, hosted on [GitHub Pages](https://ciesls.github.io/tallio/).
The site is plain HTML and CSS; GitHub Pages serves the repository root from `main`.

- `index.html`: product description, feature tour, Free and Pro, and frequently asked questions.
- `pl/index.html`: Polish homepage, a translation of `index.html` with Polish captures (`screenshots/framed/pl-*.webp`). Change both together, and keep app terms as in the app (Limity, Analizy, Cykliczne).
- `404.html`: not-found page in English and Polish. It uses `/tallio/` absolute URLs, so update them for a custom domain.
- `support.html`: contact and troubleshooting.
- `styles.css`: shared responsive design.
- `screenshots/`: displayed images use the approved ASC design and current app captures, with silver iPhone 17 Pro frames applied using frames-cli and transparent WebP exports without marketing headlines. Dated image URLs keep cached older assets from appearing on the page.
- Shortcuts, Siri, and Apple Intelligence copy reflects the current native actions and their language, Pro, and device requirements.
- `sitemap.xml`: public page URLs. Update `lastmod` when a page changes.
- `app-icon-108.png`: small header and footer icon; `app-icon.png` is the 1024 px original.

The privacy policy lives at [`legal/privacy.html`](legal/privacy.html) so the product, support, and legal pages deploy together.

To preview locally, run `python3 -m http.server 8000` and open `http://localhost:8000`.
No package installation or build step is required.

Tallio for iPhone and iPad is available on the [App Store](https://apps.apple.com/app/id6793468900).
The iPad feature-tour panel shows the native Activity layout in Tallio 1.3.
Download links and the official Apple badge point to that listing. Tallio is free; Tallio Pro
is a one-time household unlock. Prices verified on Apple’s public listings on November 16, 2026:
US $4.99 and 24,99 zł in Poland. Other storefront prices may vary.

Internal links and assets are relative so the site supports both the `/tallio/` project path
and a future custom-domain root. When a domain is purchased, configure it in GitHub Pages,
set the domain provider's DNS records, and update canonical, Open Graph, Twitter image,
and sitemap URLs. Keep HTTPS enabled.


September 22 product refresh: compact interactive feature tour, Siri and Shortcuts stories, Free/Pro comparison, and fresh Activity captures from app commit 4d5a1cc on iOS 27. Activity images use frames-cli silver iPhone 17 Pro frames (1350×2760). No mailing-list data is collected. Product styles are in product.css; support and legal documents retain styles.css.

September 28: Tallio Pro shows US $4.99 as a one-time purchase, with local storefront prices varying. Analytics, category detail, budgets, and recurring images were refreshed from app source dbfcb805 using isolated sample data and the same silver frames-cli device treatment.

November 30, 2026 refresh for Tallio 1.5: feature tour rebuilt from the approved 1.5 App Store captures (app origin/main 89c70001, sample data), framed with frames-cli (iPhone 18 Pro Max Black, iPad Pro 13-inch, iPhone Duo Night Sky in closed, half-open and unfolded postures) and exported as transparent WebP (`screenshots/framed/*-20261130.webp`). New "One ledger. Every screen." section covers iPad and iPhone Duo; a "What's inside" grid lists the main Free and Pro features; Shortcuts adds card payments from Wallet, Control Center and Lock Screen controls, and Find Entries. Feature copy is reconciled with `release/features.json` (production switches only) and the in-app release notes.

December 19, 2026 refresh for Tallio 2.0: every product image now shows the 2.0 Lit ledger screens, taken from the owner-approved 2.0 App Store captures (app `appstore/2.0` 43833f3a, `--release-features production`, sample data) with the same frames-cli devices as 1.5, exported as transparent WebP at the same sizes (`screenshots/framed/*-20261219.webp`). The Recurring tab shows Recurring Overview again; the iPad Activity slot uses the History split view with details beside the list. The 1.5 images stay in the repository, unreferenced.
