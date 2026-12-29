# Dependency maintenance

Use the Node.js major in `.node-version` (also read by the Cloudflare Pages
build), and `npm ci --no-audit --no-fund` to reproduce the committed lockfile. Run
`npm outdated` and `npm audit` before and after an intentional dependency
refresh; do not apply `npm audit fix --force` to downgrade the Astro adapter
across major versions merely to satisfy a suggested audit remediation.

## Security overrides

- `esbuild` retains the repository's existing override, with an updated
  minimum version.
- `@cloudflare/vite-plugin` 2.2.3 pins `miniflare` directly and no longer
  installs `wrangler`. Keep the plugin's runtime dependencies together.
- `svgo > css-select, css-what`: SVGO 4.1.0 requires css-select 6 and
  css-what 7, which exclude the patched domutils 4.1 and css-what 8.1.
  Keep both selector packages on the same parser major. When changing this
  override, check that SVGO still inlines CSS on matching SVG elements only.
- `satori > fflate`: Satori 0.67.2 pins fflate 0.7.5. Keep the scoped
  override on the 0.8 line (currently locked to 0.8.4) until the clean
  install and audit checks below pass without it.

Re-evaluate scoped overrides when the corresponding upstream releases
adopt patched versions. Remove an override only after a fresh lockfile
resolution remains audit-clean and the site passes the checks below.

## Verification

Run `npm test`, then `PI_TRANSLATE_BIN=/nonexistent npm run build` to use
committed translations without running the local pi CLI.

Changes to Satori, its font/decompression dependencies, or Sharp also require
checking actual generated 1200×630 PNG social cards in all site languages.
The root card explicitly uses `boxSizing: 'border-box'`: current Satori/Yoga
would otherwise add padding outside the fixed canvas and clip the logo and
footer. The PNG-content regression test checks their original canvas regions;
PNG dimensions alone are insufficient to detect that failure.
Check representative desktop/narrow pages in both themes and verify theme
switching, favicon, fonts, article images, RSS and sitemap. Confirm the exact
merged commit's Cloudflare Pages check and read back the production site;
a successful push or preview build alone does not verify production.
