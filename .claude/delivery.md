# Delivery contract

<!-- From Stakhanov's templates/delivery.md. The agent reads this file before every ticket, after
     CLAUDE.md and the AIDD project memory it loads (aidd_docs/memory/). It describes how to
     deliver on this codebase; it grants no permission. Mode, slots and base branch live in
     .github/workflows/deliver.yml.
     This repository has no CLAUDE.md and no aidd_docs/memory/ yet: they must be generated (AIDD's
     project-memory) before any delivery, and the stack and conventions then move there.
     The caller workflow (.github/workflows/deliver.yml) is not set up yet: no agent delivers
     here yet. -->

## Project

- Product: Pléthore, the value of the `Produit` field on the agency board (organization project
  16, Supplement Bacon, shared by every product).
- Home repository for product issues: `Supplement-Bacon/plethore-all-you-can-eat` (the workspace
  repository; nothing is developed there).
- What it holds (`README.md`): the Pléthore smart banner, shipped as a WordPress plugin
  (`wordpress/`, PHP and JavaScript) and as a universal script (`embed/embed.js`, built
  copy in `dist/embed.js`, served by `smart-banner.pletho.re`). The repository is public.

## Delivery settings

- `design: optional`
  - A ticket that changes the banner without a validated frame is built from the ticket and the
    current banner; the pull request says so.
- Feature flags: none. This repository has no feature flag code. No ticket is delivered behind a
  flag here until this line names the tool and the naming convention.

## Install

Nothing to install: no `package.json`, no `composer.json`, no build step. `embed/embed.js` is
vanilla JavaScript without dependencies. Nothing here needs Docker (masked from your commands).

## Checks to run before opening a pull request

The repository has no check command and no CI on pull requests: `deploy-embed.yml` only publishes
`dist/embed.js` when it changes on `dev` (staging) or `main` (production). Until AIDD's coding
assertions name commands, a pull request holds these rules:

- `dist/embed.js` stays byte-identical to `embed/embed.js`: a change to one is copied to the other.
- A behaviour shared by both channels (mobile viewport only, six months hidden once dismissed,
  `fr` / `en`, silent failure, `https:` URLs only) changes in `embed/embed.js` and in
  `wordpress/assets/banner.js` together.

## Release note

This repository has no `changes/` folder yet: it comes with the caller workflow. Until then a
pull request writes no release note.

## Review points

Beyond the acceptance criteria, the independent reviewer checks, against the code:

- The script runs on third-party pages: no global leaks outside its `plethore-banner` namespace,
  no external asset, and an error never breaks the host page.
- URLs from the account data are rendered only when they are absolute `https:` URLs.
- The repository is public: no infrastructure identifier (AWS account, role, bucket,
  distribution) in any file.
- The WordPress plugin keeps its update-checker URL and the `%%DEFAULT_ACCOUNT_SLUG%%` placeholder.

## Out of bounds

- Paths owned in `.github/CODEOWNERS`, the deployment workflow included: change them only when the
  ticket asks; they need a maintainer's review.
- `wordpress/plugin-update-checker/`: a vendored library.
