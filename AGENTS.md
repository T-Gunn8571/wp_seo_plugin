# WordPress SEO & GEO Plugin — Agent Handoff & Engineering Standards

**Status:** Pre-Development / Scoping. Do **not** scaffold plugin code until the open decisions in [docs/SCOPING.md](./docs/SCOPING.md) are confirmed with Tom.

## Non-Negotiable Engineering Principles
1. **Zero Admin Bloat:** No nag banners, no upsell modals, no unnecessary background cron storms, no heavy runtime dependencies on the public frontend.
2. **WordPress Security Hygiene:**
   - Strict nonce verification (`wp_verify_nonce` / REST `permission_callback`) and capability checks (`current_user_can`) on every write/settings endpoint.
   - Sanitize all input on write; escape all output late (`esc_html`, `esc_attr`, `esc_url`, `wp_json_encode`) and use `$wpdb->prepare()` for any custom queries.
   - Clean, opt-in full uninstall routine (`uninstall.php`) so the plugin never leaves orphaned tables or bloat when removed.
3. **Performance First:**
   - Minimal frontend overhead: output clean `<title>`, meta tags, canonicals, social tags, and JSON-LD `@graph` cleanly in `wp_head` without triggering extra queries per tag.
   - Keep database footprint lean (native postmeta/termmeta + transients for `<5k` URL sites; only introduce custom indexable tables if multi-10k URL scale requires it).
4. **Modern Standards & Clean Isolation:**
   - Target modern PHP (`8.1+`) and WordPress (`6.5+`) unless scoping specifies older compatibility.
   - Follow WordPress Coding Standards (WPCS) and isolate all dev/build tooling cleanly inside the project directory (never pollute host system environments).
5. **Repo Hygiene:**
   - Keep secrets, `.env` files, packaged `.zip` builds, `vendor/`, and `node_modules/` strictly out of Git.
   - Update [docs/SCOPING.md](./docs/SCOPING.md) whenever requirements or architectural decisions are locked in.
