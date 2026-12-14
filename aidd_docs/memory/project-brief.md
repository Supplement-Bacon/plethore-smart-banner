# Project Brief

## What it is

- The Pléthore smart banner: a banner shown at the top of a client's website (e.g. a Paris Society venue's site) on mobile, promoting the Pléthore mobile app with an icon, a title, a subtitle and a button to an `https:` URL (store or app link).
- Two interchangeable channels render the same banner from the same per-account data:
  - a **WordPress plugin** (`wordpress/`);
  - a **universal script** `embed.js` (`embed/embed.js`), one `<script>` tag on any site.
- Banner content per client lives in `https://smart-banner.pletho.re/{account}.json`, one object per locale (`fr`, `en`) with `iconUrl`, `title`, `subtitle`, `buttonLabel`, `buttonUrl`. That data is not in this repository.

## Shared behavior

- Mobile viewports only (`window.innerWidth <= 768`).
- Hidden for about 6 months once closed (`localStorage["plethore-banner-closed-at"]`, 6 x 30 days).
- Locale from `navigator.language`: `fr` or `en`, default `en`.
- Rendered only when `buttonUrl` and `iconUrl` are absolute `https:` URLs.
- Errors are caught and logged with `console.error`; the host page never breaks.
