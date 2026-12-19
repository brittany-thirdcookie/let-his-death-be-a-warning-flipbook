# Let His Death Be A Warning — Flipbook

The 3D flipbook viewer for the **Let His Death Be A Warning** portfolio site. Hosted via GitHub Pages at:

🔗 **https://lhdbaw.thirdcookie.com/**

Embedded as an `<iframe>` from a modal on the portfolio copy of the site at [lhdbw-portfolio.webflow.io](https://lhdbw-portfolio.webflow.io/). The original client site has been decommissioned.

## What's in this repo

- The 3D flipbook viewer (Real3D Flip Book v4.20+)
- The comic preview PDF (8 pages: cover, credits, chapter title and 5 story pages)
- The vendor's bundled assets (PDF.js character maps) under `build/`

## Structure (Phase 3 buildout — June 2026)

```
.
├── index.html              # Entry point loaded by the iframe
├── build/                  # Vendor flipbook deploy (Real3D v4.20+) — bundled as-is
│   ├── js/                 # flipbook.min.js + libs/ (PDF.js, three.js, etc.)
│   ├── css/                # flipbook.min.css
│   └── assets/
│       └── cmaps/          # PDF.js character maps (CJK font support)
└── content/                # LHDBAW-specific content
    └── pdf/                # The comic preview
```

> Sounds are disabled, so no `content/mp3/`. v4.20 ships its own CSS spinner/preloader, so no `content/images/` is needed.

## Hosting

- **Platform:** GitHub Pages (free tier, public repo)
- **Custom subdomain:** `lhdbaw.thirdcookie.com` (set by the `CNAME` file)
- **DNS record:** `lhdbaw` CNAME → `brittany-thirdcookie.github.io`, in Cloudflare, DNS only (not proxied)
- **SSL:** provided by GitHub Pages

> **License activation is required.** Real3D checks its license with the vendor on load. Without activation, the viewer opens but every page is blank. Activate with the CodeCanyon purchase code at https://verify.real3dflipbook.net/. This was done for `lhdbaw.thirdcookie.com` in December 2026. If the viewer moves to another domain, check the activation again.

## Configuration

The viewer carries over the v3.35 config verbatim (`backgroundColor: #39253b`, `skin: dark`, `btnColor: #FFFDFE`, sounds off, and `btnPrint/Share/Expand/Toc` disabled) and initializes via v4.20's native `new FlipBook(el, options)` API — **no jQuery** (v4.20 dropped the dependency). v4.20 additions are limited to `rangeChunkSize: 256` (partial PDF loading, unit is KB). Two v3.35 details were modernized: `icons: "material"` was dropped (the Material set was removed in v3.28; v4.20 uses a built-in SVG set), and v3.35's CSS hack that hid the bottom menu's 9th button — confirmed to be the **Sound/Volume** toggle — is replaced by the clean `btnSound: { enabled: false }` API toggle.

## Embedding

The portfolio copy of the Webflow site (https://lhdbw-portfolio.webflow.io/) loads this viewer in an `<iframe>` inside the comic modal. Its `src` should be:

`https://lhdbaw.thirdcookie.com/`

Do not use the old `github.io` address in an embed. GitHub redirects it through `http://`, which browsers block inside an HTTPS page, so the modal stays blank.

To update the comic, replace `content/pdf/Let-His-Death-Be-A-Warning-Preview.pdf` and keep the same filename. No code change is needed.

## Copyright

- **Comic content** — © Let His Death Be A Warning / its owners. All rights reserved.
- **Real3D Flip Book** — licensed to Brittany / Third Cookie LLC. Vendor code is included for deployment purposes only and is governed by the vendor's license terms; not freely redistributable.
- **Integration code** (HTML/CSS/JS specific to this deployment) — © Third Cookie LLC.

This repository is public to enable GitHub Pages hosting on the free plan. Public visibility does NOT grant rights to copy, reuse, or redistribute the contents.

---

Built and maintained by [Brittany](https://github.com/brittany-thirdcookie) at [Third Cookie LLC](https://thirdcookie.com).
Related: [`let-his-death-be-a-warning`](https://github.com/brittany-thirdcookie/let-his-death-be-a-warning) (private — Webflow custom code for the main LHDBAW site).
