# Julian97.github.io

A frozen snapshot of my first portfolio site (2022–2023): freelance photography and design work, from before Accurova and TheBooleanJulian existed.

<!-- tbj:archived:start · managed by tbj-brand — edits inside are overwritten -->
> [!NOTE]
> **Archived.** This project is kept for reference and is no longer maintained. Its successor is **[thebooleanjulian.github.io](https://github.com/TheBooleanJulian/thebooleanjulian.github.io)**.
<!-- tbj:archived:end -->

**Archive copy:** https://julian97.thebooleanjulian.dev

## What it was

A one-page portfolio for my freelance photography and design work:

- **My Story / Services**: photography, graphic design, video editing and website design
- **Portfolio**: portraits, headshots, graduation, couple, birthday, wedding, mass group, sports, product and poster work
- **Clients**: NUS Formula SAE, NUS Political Association, Proform Basketball, Tanaka Optical SG, Wah So Shiok and others
- **Testimonials, Team, Contact**

It was built on the free [Bethany](https://bootstrapmade.com/bethany-free-onepage-bootstrap-theme/) Bootstrap 5 theme by BootstrapMade and served by GitHub Pages until 2026-12-10. The content is unchanged from the last update in May 2023. The archive copy adds only a small "archived" notice, and two leftover placeholder testimonials from the theme were removed from the source.

## Status

Archived. Not maintained. Contact details, prices and services on the page are out of date. The contact form never worked (it posts to a PHP script that neither GitHub Pages nor Cloudflare can run). For current work, see [thebooleanjulian.dev](https://thebooleanjulian.dev) and [accurova.com](https://accurova.com).

## Layout

| Path | What |
|---|---|
| `index.html` | The site (single page) |
| `privacy.html` | Privacy policy page |
| `inner-page.html`, `portfolio-details.html` | Unused theme pages |
| `assets/img/` | Portfolio photos (full-size originals, 4–13 MB each), client logos, testimonial photos |
| `assets/css`, `assets/js`, `assets/vendor/` | Theme styles, scripts and vendored libraries (Bootstrap, AOS, GLightbox, Isotope, Swiper) |
| `forms/contact.php` | Theme contact-form stub (not functional) |
| `wrangler.jsonc`, `.assetsignore` | Cloudflare Workers static-assets config for the archive copy |

## Run locally

It's plain static HTML. Open `index.html` directly, or:

```sh
python -m http.server 8000
```

## Hosting

- **Cloudflare Workers** (static assets, no Worker code): `julian97.thebooleanjulian.dev`. Deploy by hand with `npx wrangler deploy` from a clone; nothing deploys automatically.
- **GitHub Pages** is switched off (it served the original at `thebooleanjulian.dev/Julian97.github.io/` until 2026-12-10).

## Credits and licence

- Theme: [Bethany](https://bootstrapmade.com/bethany-free-onepage-bootstrap-theme/) by [BootstrapMade](https://bootstrapmade.com/), under the [BootstrapMade licence](https://bootstrapmade.com/license/) (the footer credit link is required and is kept).
- Vendored libraries keep their own licences.
- Photos, logos and text: © Julian Cheung and the respective clients. Not licensed for reuse.

<!-- tbj:footer:start · managed by tbj-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
