# ApnaSantha website

The public landing page for ApnaSantha (అప్నా సంత, "our market"): a direct farm-to-buyer marketplace for Telangana.
The app itself lives in the separate `apnasantha` repository.

A single static page with no build step:

```
index.html            the page (inline CSS and JS; fonts from Google Fonts)
assets/img/           logo, favicon, hero and section photos
assets/categories/    produce category photos (same as the app)
assets/exchange/      waste-exchange photos (same as the app)
```

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Sign in and Get started link to `/login` and `/register` on the same domain: on apnasantha.in the
server sends those paths to the web app (see `deploy/caddy/Caddyfile` in the app repo). With
`http.server` they show 404; to try them locally, serve both together (app repo `docs/WEB.md`).

## Deploy

The live site is served by Caddy on the VPS next to the web app, which owns `/login`, `/register`,
`/verify-otp`, `/welcome`, `/help`, `/legal/*`, `/buyer/*`, `/farmer/*`, `/_expo/*`, `/assets/assets/*` and
`/assets/node_modules/*`. Don't add website files at those paths.

## Content notes

- The listing card in the hero is an **example** listing. Real prices are set by farmers in the app.
- Contact email: `apnasantha.support@gmail.com` (the same address as the app's `supportEmail`). It appears in the Contact section, the footer and the script that builds the mailto link; change all three together.
- **App store buttons** (footer): set the links in `STORE_LINKS` near the end of the script in `index.html`. While a link is empty its button shows as "Coming soon". Google Play: `https://play.google.com/store/apps/details?id=in.apnasantha.app` once the app is released from the internal track. App Store: `https://apps.apple.com/app/id<App Store ID>` once the app is live.
- Facts on the page come from the app: verification (1 to 2 working days), no commission today, payment directly to the farmer (cash or UPI), English and Telugu, Nizamabad as the first district. Update the page if any of these change.
- **Plan ahead** (buyers) and **Grow** (farmers) describe the app's harvest calendar, crop requests and Grow tab (community Q&A, crop guides, compare with paddy, demand near you, crop calendar with 7 am reminders). The okra crop calendar card is an **example** that follows the app's real okra schedule (`src/modules/grow/data/crops.ts` in the app). Update the page if those steps or numbers change in the app.
- Photos are from Pexels and Unsplash under their free licenses (see `CREDITS` in the app's `assets/` folders).

## Branching

- **develop**: all work is committed and pushed here.
- **master**: what is live on the website. It changes **only** by merging a pull request from `develop` on GitHub.

Turn on the local guard once after cloning:

```bash
git config core.hooksPath .githooks
```

- `.githooks/pre-commit` refuses commits on master; `.githooks/pre-push` refuses pushes to master.
- The `master guard` GitHub Action fails any pull request into master that is not from `develop`, and flags any commit that reaches master without one.
- A GitHub ruleset on master requires a pull request and a passing `master guard` check, allows merge commits only (so develop and master never diverge), and blocks force pushes and branch deletion.
