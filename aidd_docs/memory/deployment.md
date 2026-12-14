# Deployment

## Universal embed

- `.github/workflows/deploy-embed.yml` runs on a push to `dev` (environment `staging`) or `main` (environment `production`) that changes `dist/embed.js`, or on a manual dispatch that names its environment (production only from `main`).
- It assumes an AWS role through GitHub OIDC (region `eu-west-3`), uploads `dist/embed.js` to S3 as `embed.js` with a one-year immutable cache, then invalidates `/embed.js` on CloudFront.
- Role, bucket and distribution come from GitHub environment secrets (`DEPLOY_ROLE_ARN`, `EMBED_S3_BUCKET`, `EMBED_CF_DISTRIBUTION_ID`). The repository is public: never write their values anywhere.
- Production URL: `https://smart-banner.pletho.re/embed.js`.

## WordPress plugin

- No workflow packages or publishes the plugin. Packaging (zip, per-client account slug in place of `%%DEFAULT_ACCOUNT_SLUG%%`) and the hosting of `plugin-metadata.json` and of the per-account `{account}.json` files happen outside this repository.
