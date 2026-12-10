# Project Scoping & Decision Log

**Created:** 2026-12-10
**Owner:** Thomas B. Gunson (Tom)
**Status:** Open — awaiting final scoping answers before scaffolding v1.

---

## 1. Identity & Distribution
- [ ] **Final Plugin Name & Slug:** TBD *(current folder placeholder: `wp-seo-plugin`)*
- [ ] **Dedicated Git Repository:** Planned (private GitHub repo once named/scoped)
- [ ] **Distribution Target:**
  - [ ] Private agency / personal tool (lean, zero upsell nags, optional white-labeling for Northern / TAG / personal sites)
  - [ ] Public WordPress.org / commercial release (requires WP.org guidelines, i18n text-domain, licensing/auto-updater)

---

## 2. Core Feature Scope (v1 vs. Future Releases)

### A. On-Page Meta & Social Cards
- [ ] Per-post, page, CPT, and taxonomy overrides: Title, Meta Description, Canonical URL, `robots` (`noindex`, `nofollow`, `max-snippet`, `max-image-preview`)
- [ ] Global title/meta templates with token variables (e.g., `%%title%%`, `%%sitename%%`, `%%sep%%`)
- [ ] Open Graph & X/Twitter card tags + default fallback image
- [ ] Live Google SERP desktop/mobile pixel-width preview

### B. Structured Data (JSON-LD `@graph`)
- [ ] Core connected `@graph`: `WebSite`, `Organization` / `Person`, `WebPage`, `BreadcrumbList`, `Article` / `BlogPosting`
- [ ] Extended schema modules needed in v1:
  - [ ] `LocalBusiness`
  - [ ] `FAQPage`
  - [ ] `Product` (WooCommerce)
  - [ ] `HowTo` / `Event`
  - [ ] Per-post custom JSON-LD override / validator

### C. Technical SEO & GEO
- [ ] XML Sitemaps: extend WP core `wp-sitemap.xml` vs. dedicated custom sitemap (with image sitemap + noindex exclusion)
- [ ] `robots.txt` virtual/file editor
- [ ] 301 / 302 / 410 Redirect Manager (+ optional 404 monitor)
- [ ] Breadcrumb block / shortcode / template tag
- [ ] **GEO (Generative Engine Optimization) features:**
  - [ ] `llms.txt` generator & per-post inclusion/exclusion controls
  - [ ] AI crawler access rules (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, etc.)
  - [ ] Entity / citation-readiness checks (clear definitions, structured answers, author E-E-A-T signals)

### D. Editor Analysis ("Traffic Lights" vs. Technical Audit)
- [ ] Traditional Yoast-style keyword density + readability (Flesch, passive voice, transition words)
- [ ] OR streamlined technical/editorial checklist (H1-H6 hierarchy, pixel-width title/meta truncation, internal link suggestions, missing image alt text, schema completeness)

### E. Migration Importers
- [ ] 1-click metadata importer from:
  - [ ] Yoast SEO (`_yoast_wpseo_*`)
  - [ ] Rank Math (`rank_math_*`)
  - [ ] All in One SEO (AIOSEO)

---

## 3. Target WordPress Stack
- [ ] **Minimum PHP version:** `8.1+` / `8.2+` (TBD)
- [ ] **Minimum WordPress version:** `6.5+` (TBD)
- [ ] **Editors & Page Builders to support:**
  - [ ] Gutenberg / Block Editor (React sidebar panel via `@wordpress/plugins` + REST API)
  - [ ] Classic Editor (metabox)
  - [ ] ACF (Advanced Custom Fields) content analysis / variable support
  - [ ] Elementor
  - [ ] Bricks / Divi / Beaver Builder
- [ ] **Ecosystem requirements:**
  - [ ] WooCommerce
  - [ ] WordPress Multisite
  - [ ] Multilingual (WPML / Polylang)
  - [ ] Headless exposure (WP REST API / WPGraphQL)

---

## 4. Local-Only vs. External / AI Integrations
- [ ] **100% self-contained & deterministic** (zero external API calls, zero latency)
- [ ] **Optional BYO-key / local LLM hooks** for meta drafting, schema suggestions, or GEO/entity gap analysis
- [ ] **Optional GSC / GA4 integration** (read-only performance insights inside WP admin)

---

## 5. Scale & Local Dev Harness
- [ ] **Target site scale:** `<5k` URLs (native postmeta + transients) vs. `50k+` URLs (custom indexable table)
- [ ] **Local WordPress test harness:** Existing Docker/LocalWP/staging site vs. lightweight containerized WordPress + MariaDB environment on `hivemind`

---

## Session Log
- **2026-12-10:** Initialized standalone project workspace and Git repository at `/home/tgunson/Projects/wp-seo-plugin`. Captured initial scoping framework prior to development.
