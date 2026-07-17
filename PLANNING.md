# Premium Theme — Architecture & Build Plan (Phase 1)

## 1. Why build on Dawn instead of from a blank folder

Dawn is Shopify's reference Online Store 2.0 theme. Using it as the base — rather than
writing every base template from scratch — buys three things a "fully custom" theme
would otherwise have to reinvent and re-test:

- **Guaranteed OS 2.0 compliance**: JSON templates, section groups (`header-group.json`,
  `footer-group.json`), app blocks, and the theme editor's block/section API all already
  work correctly. This satisfies the brief's requirement to "remain compatible with
  future Shopify Online Store 2.0 updates."
- **Accessibility and semantics already audited**: Dawn ships with correct ARIA roles,
  focus-trap handling in modals/drawers, skip links, and keyboard navigation. Rebuilding
  this from zero risks silently failing the WCAG 2.2 / Lighthouse Accessibility 100 target.
- **Cart/AJAX/section-rendering primitives already correct**: `cart.js`, `global.js`, and
  the Section Rendering API calls in Dawn handle Shopify's quirks (variant IDs, line item
  properties, money formatting, cart drawer re-render) in ways that are easy to get subtly
  wrong when hand-rolled.

Every Dawn file we keep will be reviewed and, where the brief calls for more (AI search,
mega menu, layered nav, etc.), replaced or extended in its own phase. Nothing ships
"as Dawn" — sections like `main-product.liquid`, `header.liquid`, `facets.liquid`, and
`main-search.liquid` are explicitly rebuilt in Phases 3, 4, 6, and 7. Dawn is the
foundation slab, not the finished floor.

## 2. Folder structure

```
premium-theme/
├── assets/              # CSS, JS, SVG icons, compiled/minified output
│   └── ai/              # AI recommendation + search engine JS modules (Phase 9)
├── blocks/               # OS 2.0 theme blocks (granular, nestable editor blocks)
├── components/           # Non-Shopify-specific shared UI primitives (pure CSS/JS
│                          # building blocks referenced by multiple sections —
│                          # buttons, badges, skeleton loaders, swatches)
├── config/
│   ├── settings_schema.json   # Theme Customizer global settings (Phase 2)
│   └── settings_data.json     # Default values
├── layout/
│   ├── theme.liquid           # Main layout (resource hints, critical CSS, fonts)
│   └── password.liquid
├── locales/               # en.default.json + translations
├── sections/
│   ├── ai/                 # AI Recommended Products, Personalized Homepage (Phase 9)
│   ├── homepage/            # Hero Slider, Video Banner, Lookbook, etc. (Phase 8)
│   └── *.liquid             # Global + Dawn-derived sections (header, footer, cart, PDP, PLP)
├── snippets/
│   ├── ai/                  # AI search + recommendation partials
│   ├── mega-menu/            # Mega menu partials (Phase 3)
│   ├── product-page/         # PDP partials (Phase 7)
│   └── collection-page/       # PLP/facets partials (Phase 6)
└── templates/              # JSON templates mapping routes to section groups
```

**Rules enforced across every phase:**
- No section duplicates logic that exists in a snippet — sections compose snippets.
- No snippet duplicates logic that exists in `components/` — components are the leaf nodes.
- Every new feature ships as: schema (Customizer settings) + Liquid + scoped CSS +
  scoped JS module (ES6, no globals except the documented custom-event bus).
- JS communicates between independent components (e.g., cart drawer ↔ free-shipping bar)
  via `CustomEvent` dispatched on `document`, not direct function calls — this keeps
  every module independently loadable/deferrable, which matters for code-splitting and
  INP.

## 3. Naming conventions

| Type | Convention | Example |
|---|---|---|
| Section | `kebab-case`, prefixed by domain when ambiguous | `sections/ai/ai-recommended-products.liquid` |
| Snippet | `kebab-case`, verb-free noun phrase | `snippets/mega-menu/mega-menu-panel.liquid` |
| CSS asset | `component-<name>.css`, loaded via `{% stylesheet %}` or scoped `<link>` per section | `component-mega-menu.css` |
| JS module | `<feature>.js`, one default export, registers one custom element or one init function | `mega-menu.js` |
| Custom element | `<theme-mega-menu>`, `<ai-search>`, etc. — matches Dawn's pattern of encapsulating behavior in custom elements | — |
| Metafield namespace | `custom.*` for merchant content, `ai.*` reserved for future AI API integration fields | `product.metafields.custom.size_chart` |

## 4. Performance architecture (applies to every later phase, not a standalone step)

- **Critical CSS**: `layout/theme.liquid` inlines a small critical stylesheet (above-the-fold
  header/hero) and defers everything else via `media="print" onload="this.media='all'"`.
- **JS loading**: all feature JS modules are `type="module"` + `defer`; nothing blocks
  first paint. Heavy modules (gallery zoom, AI search) are dynamically `import()`-ed on
  interaction (hover/focus/click) rather than on page load.
- **Images**: `image_tag` with explicit `widths`, `sizes`, and `loading="lazy"` (except
  the LCP hero image, which is `loading="eager"` + `fetchpriority="high"` and preloaded
  in `<head>`).
- **Resource hints**: `preconnect` to `cdn.shopify.com` and the Shopify CDN's image
  domain live in `theme.liquid` from Phase 2 onward; `prefetch` for predictive
  navigation is added in Phase 4 (search) and Phase 6 (collection pagination).
- **Fonts**: theme settings expose Shopify's native font picker; selected fonts are
  preloaded as `woff2` with `font-display: swap`.

## 5. Phase-to-file map

This is the concrete deliverable list for the remaining 12 phases, so scope is explicit
before code is written:

| Phase | Key new/rebuilt files |
|---|---|
| 2 — Global components | `layout/theme.liquid`, `sections/header.liquid`, `sections/footer.liquid`, `config/settings_schema.json` |
| 3 — Mega menu | `snippets/mega-menu/*`, `assets/mega-menu.css`, `assets/mega-menu.js` |
| 4 — AI search | `sections/predictive-search.liquid` (rebuilt), `snippets/ai/*`, `assets/ai/search-engine.js` |
| 5 — AJAX cart | `sections/cart-drawer.liquid` (rebuilt), `assets/cart.js` (extended), `snippets/cart-*` |
| 6 — Collection/PLP | `sections/main-collection-product-grid.liquid` (rebuilt), `snippets/collection-page/*`, `assets/facets.js` (extended) |
| 7 — Product page | `sections/main-product.liquid` (rebuilt), `snippets/product-page/*` |
| 8 — Homepage sections | `sections/homepage/*` (12+ sections) |
| 9 — AI recommendation engine | `assets/ai/recommendation-engine.js`, `sections/ai/*` |
| 10 — Performance pass | audits + refactors across all of the above, no new files |
| 11 — SEO/accessibility | `snippets/meta-tags.liquid` (extended), JSON-LD snippets, audits |
| 12 — Testing | theme-check config, manual QA checklist |
| 13 — Production build | final `.zip`, changelog |

## 6. What's already true of this scaffold (inherited from Dawn, kept as-is for now)

- `.theme-check.yml` — Shopify's official linter config, catches Liquid errors, deprecated
  filters/tags, and performance anti-patterns before we ship each phase.
- `.prettierrc.json` — formatting consistency across `.liquid` files.
- OS 2.0 template JSON files (`templates/*.json`) and section groups already wire routes
  to sections correctly — Phase 8 adds new homepage sections into `templates/index.json`
  rather than replacing the routing mechanism.

## 7. Immediate next step

Phase 2 (Global Components: Header, Footer, Theme Settings) is the first phase that
writes real feature code. It depends on decisions that affect every later phase —
color/typography token structure, header layout variants (logo-center vs. logo-left,
sticky behavior), and how many top-level settings groups to expose — so I'll confirm
those before generating `settings_schema.json`, since that file is expensive to
restructure later once sections start referencing its setting IDs.
