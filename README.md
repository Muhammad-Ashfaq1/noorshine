# NoorShine WordPress Commerce

Production-oriented source for the NoorShine WooCommerce launch:

- `wp-content/themes/noorshine/` — responsive custom WooCommerce theme.
- `wp-content/plugins/noorshine-product-designer/` — 2D SVG product designer MVP.
- `data/` — category structure, original draft concepts, and photographed catalog descriptions and prices.
- `assets/storefront/` — optimized owner photos and homepage banner used by the production catalog.
- `scripts/` — secure, idempotent WordPress/WooCommerce REST automation.
- `docs/` — audit, research, deployment, backup, testing, and approval notes.

Production uses WooCommerce's official Storefront theme and native shop, category, product, cart, and account pages. The 20 photographed listings are visible in the catalog with their existing PKR prices and out-of-stock status. The custom NoorShine theme and Product Designer are retained for recovery.

## Quick start

1. Copy `.env.example` to `.env` and add a revocable WordPress Application Password and WooCommerce REST keys. Never use the primary WordPress password.
2. Revoke and replace any exposed credentials before running the authenticated read-only audit with `npm run audit`. Use `npm run audit -- --public` to check discovery anonymously.
3. Create a Hostinger backup and follow `docs/DEPLOYMENT.md`.
4. Use `npm run categories:sync -- --dry-run` and `npm run products:import -- --dry-run` before any live write. Add `--offline` to plan from the local catalog without contacting the website.

See `docs/OWNER-APPROVALS.md` for the decisions still required.

## Photographed catalog source

Manage the live products from WooCommerce. The owner-photo script supports importing these source files into a draft catalog. Its `apply` mode uses the WebP files in `assets/storefront/`. The legacy custom-theme preview option remains available for a draft catalog running the NoorShine theme.

To regenerate crops from archived originals on macOS, point `NOORSHINE_OWNER_SOURCE_DIR` to the recovered `captured-images` directory and run `node scripts/owner-photo-catalog.mjs prepare /path/to/banner.png`. Review the files in `dist/owner-catalog/` before replacing their optimized counterparts.
