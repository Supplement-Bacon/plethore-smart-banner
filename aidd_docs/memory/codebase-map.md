# Codebase Map

| Path | What it holds |
| --- | --- |
| `embed/embed.js` | Source of the universal script |
| `dist/embed.js` | Deployed copy of `embed/embed.js`; a push changing it on `dev` or `main` triggers the deploy |
| `wordpress/index.php` | Plugin bootstrap, activation hook, update checker |
| `wordpress/settings-page.php` | Admin settings page (account slug) |
| `wordpress/banner-injector.php` | Enqueues the banner assets on the front end |
| `wordpress/assets/` | `banner.js`, `banner.css` |
| `wordpress/template/banner.html` | Banner markup filled by `banner.js` |
| `wordpress/plugin-metadata.json` | Update-checker metadata template (still placeholder sections and icons) |
| `wordpress/plugin-update-checker/` | Vendored third-party library: do not edit |
| `.github/workflows/deploy-embed.yml` | CDN deploy of `dist/embed.js` |
| `aidd_docs/tasks/` | Plans of past work (historical) |
