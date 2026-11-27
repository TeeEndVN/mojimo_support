# mojimo_support

Support for the Mojimo app: legal documents, bug reports and feature requests.

## Report a bug or suggest a feature

[Open an issue](https://github.com/TeeEndVN/mojimo_support/issues/new/choose) and pick a form:

- **Bug report**: what happened, steps to reproduce, the part of the app, the app version and your device.
- **Feature request**: the problem you want solved, what Mojimo should do, and how important it is to you.

Issues are public. Don't post your email, passwords or other personal information, and blur private content in screenshots. For account, privacy or payment questions, email us instead (see [Contact](#contact)).

## Website

Landing page: https://mojimo.teeendvn.com/

| Page | File |
|---|---|
| Mojimo landing page | [`index.html`](index.html) |
| Support hub | [`legal/index.html`](legal/index.html) |
| Privacy Policy | [`legal/privacy.html`](legal/privacy.html) |
| Terms of Use | [`legal/terms.html`](legal/terms.html) |
| Delete account and data | [`legal/delete-account.html`](legal/delete-account.html) |
| Android App Links | [`.well-known/assetlinks.json`](.well-known/assetlinks.json) |
| Not found page | [`404.html`](404.html) |
| Blog | [`blog/index.html`](blog/index.html), posts in [`_posts/`](_posts) |
| Crawler rules | [`robots.txt`](robots.txt) (`/sitemap.xml` and `/feed.xml` are generated) |
| Link preview image | [`assets/og-image.jpg`](assets/og-image.jpg) (source [`assets/og-image.svg`](assets/og-image.svg)) |

GitHub Pages builds the site with Jekyll. Pages without front matter (the landing page, legal pages, `404.html`, `robots.txt`) are copied as they are; only the blog uses the layouts in [`_layouts/`](_layouts) and [`assets/css/blog.css`](assets/css/blog.css). The landing page has its styles inline; the legal pages share [`legal/style.css`](legal/style.css). Both use the same look as https://teeendvn.com/ (Inter font, same colours, light and dark mode). Icons live in [`assets/`](assets).

## Contact

support@teeendvn.com

---

## Maintaining this repo

### Hosting the legal pages

**GitHub Pages** (repository must be public on a free plan):

1. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
2. The landing page is served at `https://mojimo.teeendvn.com/` and the legal pages at `https://mojimo.teeendvn.com/legal/privacy.html` (and so on).

Pages builds with Jekyll ([`_config.yml`](_config.yml)). Files without front matter are copied unchanged.

The custom domain comes from the [`CNAME`](CNAME) file (`mojimo.teeendvn.com`). DNS is on Cloudflare: a `CNAME` record `mojimo` → `teeendvn.github.io`, set to *DNS only*, so GitHub can issue the HTTPS certificate. Old `teeendvn.github.io/mojimo_support/` links redirect to the new domain.

**Cloudflare Pages** (works with a private repository, but issues need the repository to be public):

1. Create a project from this repository, production branch `main`.
2. Leave the build command empty and set the output directory to `legal`.
3. Pages are served at `https://<project>.pages.dev/privacy.html`. With `legal` as the output directory the landing page, the header icon and the "Mojimo home" links are not deployed; set the output directory to the repository root to include them.

### App Links

[`.well-known/assetlinks.json`](.well-known/assetlinks.json) verifies `mojimo.teeendvn.com` for the Android app `com.teeendvn.mojimo.prod`, so Play Console's Deep links page lists the domain as verified.

- It lists two SHA-256 fingerprints: the app signing key and the upload key, both from Play Console → Test and release → App integrity → App signing. Update it if a key changes.
- The app claims only `https://mojimo.teeendvn.com/scan`, so the landing and legal pages still open in the browser.
- Keep the file at this path. Android reads it from the domain root and doesn't follow redirects. `_config.yml` lists it under `include`, because Jekyll skips dot-folders by default.

Check it:

```sh
curl -sI https://mojimo.teeendvn.com/.well-known/assetlinks.json
curl -s "https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://mojimo.teeendvn.com&relation=delegate_permission/common.handle_all_urls"
adb shell pm verify-app-links --re-verify com.teeendvn.mojimo.prod
adb shell pm get-app-links com.teeendvn.mojimo.prod
```

### Blog

Posts are Markdown files in [`_posts/`](_posts) named `YYYY-MM-DD-slug.md`; the URL is `/blog/slug/`. Front matter:

```yaml
---
title: "Post title"
description: "One or two sentences for search results and the blog list."
image:
  path: /assets/blog/slug/og.jpg
  width: 1200
  height: 630
  alt: What the preview image shows
---
```

- Put images in `assets/blog/<slug>/`, about 900px wide JPEG, each with alt text and a caption.
- `jekyll-seo-tag` adds the title, description, canonical URL, Open Graph and X tags, and `BlogPosting` JSON-LD.
- `image` is the link preview: a 1200x630 JPEG with alt text. A page without one gets the site's `og-image.jpg` and its alt text, and every page gets `og:locale` `en_US`, from `defaults` in [`_config.yml`](_config.yml). The first post's preview (`assets/blog/gacha/og.jpg`) is its word lookup screenshot centred on the landing page preview's blue.
- Use only the hyphen `-`, never em or en dashes (see [`CLAUDE.md`](CLAUDE.md)).
- Preview locally (Ruby 4 works with the pinned [`Gemfile`](Gemfile)):

  ```sh
  bundle config set --local path vendor/bundle
  bundle install
  bundle exec jekyll serve
  ```

  Then open http://localhost:4000/blog/.
- The images in the first post come from the app's screenshot tests: `SCREENSHOT_DIR=<dir> flutter test test/screenshots` in mojimo_flutter.

### Search and link previews

- Every page has a `<title>`, a meta description, a `rel="canonical"` URL on `https://mojimo.teeendvn.com/...` and Open Graph tags. Give a new page the same set.
- `jekyll-sitemap` generates `/sitemap.xml` (static pages, the blog and every post) and `jekyll-feed` generates `/feed.xml`. Nothing to update by hand.
- The landing page has a `MobileApplication` JSON-LD block. Keep its description and Play URL in line with the page, and don't add ratings without real data.
- [`assets/og-image.jpg`](assets/og-image.jpg) (1200×630) is the link preview image. It is built from [`assets/og-image.svg`](assets/og-image.svg), which embeds the app icon from `mojimo_flutter/assets/svgs/app_logo.svg`. To regenerate it on macOS:

  ```sh
  sed '1s/viewBox="0 0 1200 630"/viewBox="0 -285 1200 1200"/; 1s/height="630"/height="1200"/' assets/og-image.svg > /tmp/og-square.svg
  qlmanage -t -s 1200 -o /tmp /tmp/og-square.svg
  sips --cropToHeightWidth 630 1200 /tmp/og-square.svg.png -s format jpeg -s formatOptions 90 --out assets/og-image.jpg
  ```

- Search Console: the domain property `mojimo.teeendvn.com` is verified with a DNS TXT record on Cloudflare. Submit `https://mojimo.teeendvn.com/sitemap.xml` there.

### Where the links go

- Google Play Console: Privacy policy URL, Data safety form, Account deletion URL (`delete-account.html`).
- App Store Connect: Privacy Policy URL, Support URL (this repository or `legal/index.html`); Terms of Use in the description or as a custom EULA.
- In the app: Settings and the Pro paywall link the legal pages. Settings → **Send feedback** opens [`issues/new/choose`](https://github.com/TeeEndVN/mojimo_support/issues/new/choose). Profile → **Delete account** deletes the account after two confirmations, so keep `delete-account.html` in line with what the app deletes.

### Issue forms

- [`.github/ISSUE_TEMPLATE/bug_report.yml`](.github/ISSUE_TEMPLATE/bug_report.yml) adds the `bug` label.
- [`.github/ISSUE_TEMPLATE/feature_request.yml`](.github/ISSUE_TEMPLATE/feature_request.yml) adds the `enhancement` label.
- [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml) turns off blank issues and points private questions to email.
- Keep the "Part of the app" lists in both forms in line with the app's features.

### Editing the legal pages

- Update the effective date at the top of `privacy.html` and `terms.html` whenever their content changes.
- Keep the Privacy Policy in sync with the Google Play Data safety form and the App Store privacy labels.
