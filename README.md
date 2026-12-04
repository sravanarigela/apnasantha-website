# ManaSantha website

The public landing page for ManaSantha (మన సంత, "our market"): a direct farm-to-buyer marketplace for Telangana.
The app itself lives in the separate `manasantha` repository.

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

## Deploy

Any static host works (GitHub Pages, Netlify, Cloudflare Pages, S3). Upload the folder as is.

## Content notes

- The rate board and the listing card on the page are **example** listings, labelled as such. Real prices are set by farmers in the app.
- Facts on the page come from the app: verification (1 to 2 working days), no commission today, payment directly to the farmer (cash or UPI), English and Telugu, Nizamabad as the first district. Update the page if any of these change.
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
