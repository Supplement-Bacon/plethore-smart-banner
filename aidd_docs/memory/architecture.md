# Architecture

## Stack

- Vanilla JavaScript, no dependency, no build step, no `package.json`.
- WordPress plugin in PHP (header: `Requires PHP: 7.4.0`, `Version: 1.0.0`), self-updating through the vendored `yahnis-elsts/plugin-update-checker` v5.

## WordPress plugin

- `wordpress/index.php`: plugin bootstrap. On `init` it registers the update checker (`https://smart-banner.pletho.re/plugin-metadata.json`), the settings page and the banner injector. On activation it sets the option `plethore_smart_banner_account_slug` to the placeholder `%%DEFAULT_ACCOUNT_SLUG%%`, replaced per client when the plugin is packaged (outside this repository).
- `wordpress/settings-page.php`: **Settings > Plethore Smart Banner**, one field (account slug).
- `wordpress/banner-injector.php`: when a slug is set, enqueues `assets/banner.js` and `assets/banner.css` and passes `PlethoreBannerData` (`dataUrl`, `templateUrl`) to the script.
- `wordpress/assets/banner.js`: fetches `template/banner.html` and the account JSON, fills the template, prepends it to `<body>`.
- `wordpress/uninstall.php`: deletes the option.

## Universal embed

- `embed/embed.js`: an IIFE. Reads the slug from its own `data-account` attribute at load time (falls back to the first `script[data-account]`), builds the DOM itself and injects a namespaced `<style id="plethore-banner-styles">`. No external asset.
- `dist/embed.js`: the copy deployed to the CDN, byte-identical to `embed/embed.js`.

## Keeping both channels in step

- A shared behavior (see `project-brief.md`) changes in `embed/embed.js` and `wordpress/assets/banner.js` together.
- The styles are duplicated: `wordpress/assets/banner.css` vs the inline stylesheet in `embed/embed.js`. They already differ (e.g. `z-index` 9999 vs 2147483647).
