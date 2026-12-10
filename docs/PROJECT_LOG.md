# FAUXHAUS project log

Full roadmap and setup guide: https://claude.ai/artifact/MKT2jj2BYEBULfU8qDtHuM

## Done
- 2026-12-10: Repo created. Imported Shopify Horizon v4.5.0 (Shopify/horizon @ c531fd5) as the base theme. Original Horizon README kept as HORIZON_README.md.

## Next
- Aidan: install tools, run `shopify theme dev` against the dev store.
- Phase 1: FAUXHAUS design system (colors, fonts, spacing, buttons, logo).

## Open issues
- Logo file (SVG) needed, or a wordmark gets designed in Phase 1.
- Horizon upstream updates are merged by hand; record the version each time.

## Phase 1: Brand foundation (branch phase-1-brand-foundation)
- Theme settings (config/settings_data.json, editable in Theme settings): cream background #FAF5ED, near-black olive text #2A2D21, olive #394416 buttons and selected states, square corners everywhere, Cormorant (headings) + Jost (body), thin icons, wider page width, subtle image zoom on hover. Saved also as the "FAUXHAUS" style preset.
- Header: centered logo, small uppercase menu, thin bottom border, country/language pickers hidden, announcement bar text.
- assets/fauxhaus.css: small brand layer (uppercase tracked buttons, balanced headings, selection color). Loaded after base.css.
- docs/brand/: web-ready logo files (olive wordmark, cream wordmark for dark backgrounds, 512px favicon). Upload these in the theme editor: Theme settings > Logo and favicon.
- .shopifyignore keeps docs and markdown out of the Shopify upload.

## Phase 2: Editorial homepage (branch phase-2-editorial-homepage)
- templates/index.json rebuilt from Horizon presets with FAUXHAUS copy. Order (per Aidan): full-screen hero, Featured pieces (4 portrait product cards), Featured collections, The art of the everlasting (story), brand quote, three brand promises.
- Footer newsletter copy updated.
- No custom Liquid needed: Horizon's sections covered every block. Images and collections are chosen in the theme editor.
- To do in the editor: hero image, story image, pick 3-4 collections for Shop by category once collections exist.

## Phase 3: Collection and product pages (branch phase-3-collection-product-pages)
- New custom files: `blocks/fx-breadcrumbs.liquid` (Home / Collection / Product), `sections/fx-collection-pills.liquid` (editable quick-link pills).
- Collection page: breadcrumbs, serif title, quick-link pills, horizontal filter + sort bar, 4-column portrait grid with wide gaps, swatches, badges top-right.
- Product page: thumbnails on the left + large portrait photo carousel with zoom, breadcrumbs, serif title, price, button/swatch options, add to cart, low-stock note (5 or fewer), "The FAUXHAUS promise" checklist, accordion (Details & dimensions = product description, Shipping & returns, Care), "Complete the look" recommendations.
- Not yet: reviews (needs a free reviews app decision), subtitle line like "6 FT TALL" (needs product metafields once real products exist), Shipping & Returns page link.
