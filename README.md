# Let His Death Be A Warning — Flipbook

The 3D flipbook viewer for the **Let His Death Be A Warning** website. Hosted via GitHub Pages at:

🔗 **https://flipbook.lethisdeathbeawarning.com**

Embedded as an `<iframe>` from a modal on the main LHDBAW Webflow site at [lethisdeathbeawarning.com](https://lethisdeathbeawarning.com).

## What's in this repo

- The 3D flipbook viewer (Real3D Flip Book v4.20+)
- The comic book PDF (the actual "Let His Death Be A Warning" content)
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
    └── pdf/                # The comic
```

> Sounds are disabled, so no `content/mp3/`. v4.20 ships its own CSS spinner/preloader, so no `content/images/` is needed.

## Hosting

- **Platform:** GitHub Pages (free tier, public repo)
- **Custom subdomain:** `flipbook.lethisdeathbeawarning.com`
- **SSL:** Let's Encrypt (auto-provisioned by GitHub Pages)
- **DNS record:** `flipbook` CNAME → `brittany-thirdcookie.github.io`

## Configuration

The viewer carries over the v3.35 config verbatim (`backgroundColor: #39253b`, `skin: dark`, `btnColor: #FFFDFE`, sounds off, and `btnPrint/Share/Expand/Toc` disabled) and initializes via v4.20's native `new FlipBook(el, options)` API — **no jQuery** (v4.20 dropped the dependency). v4.20 additions are limited to `rangeChunkSize: 256` (partial PDF loading, unit is KB). Two v3.35 details were modernized: `icons: "material"` was dropped (the Material set was removed in v3.28; v4.20 uses a built-in SVG set), and v3.35's CSS hack that hid the bottom menu's 9th button — confirmed to be the **Sound/Volume** toggle — is replaced by the clean `btnSound: { enabled: false }` API toggle.

## Phase 4 handoff

The main Webflow site's iframe embed must point to `https://flipbook.lethisdeathbeawarning.com/` (already CNAMEd). That change lives in the sibling [`let-his-death-be-a-warning`](https://github.com/brittany-thirdcookie/let-his-death-be-a-warning) repo's `custom-code/` and is **not** done here.

## Copyright

- **Comic content** — © Let His Death Be A Warning / its owners. All rights reserved.
- **Real3D Flip Book** — licensed to Brittany / Third Cookie LLC. Vendor code is included for deployment purposes only and is governed by the vendor's license terms; not freely redistributable.
- **Integration code** (HTML/CSS/JS specific to this deployment) — © Third Cookie LLC.

This repository is public to enable GitHub Pages hosting on the free plan. Public visibility does NOT grant rights to copy, reuse, or redistribute the contents.

---

Built and maintained by [Brittany](https://github.com/brittany-thirdcookie) at [Third Cookie LLC](https://thirdcookie.com).
Related: [`let-his-death-be-a-warning`](https://github.com/brittany-thirdcookie/let-his-death-be-a-warning) (private — Webflow custom code for the main LHDBAW site).
