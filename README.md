# Let His Death Be A Warning — Flipbook

The 3D flipbook viewer for the **Let His Death Be A Warning** website. Hosted via GitHub Pages at:

🔗 **https://flipbook.lethisdeathbeawarning.com**

Embedded as an `<iframe>` from a modal on the main LHDBAW Webflow site at [lethisdeathbeawarning.com](https://lethisdeathbeawarning.com).

## What's in this repo

- The 3D flipbook viewer (Real3D Flip Book v4.20+)
- The comic book PDF (the actual "Let His Death Be A Warning" content)
- Supporting assets (page-flip sound effects, cover images, custom CSS)

## Structure (Phase 3 buildout pending)

```
.
├── index.html              # Entry point loaded by the iframe
├── build/                  # Compiled flipbook (production)
│   ├── js/
│   ├── css/
│   └── assets/
└── content/                # LHDBAW-specific content
    ├── pdf/                # The comic
    ├── mp3/                # Page-flip sounds
    └── images/             # Cover & UI assets
```

## Hosting

- **Platform:** GitHub Pages (free tier, public repo)
- **Custom subdomain:** `flipbook.lethisdeathbeawarning.com`
- **SSL:** Let's Encrypt (auto-provisioned by GitHub Pages)
- **DNS record:** `flipbook` CNAME → `brittany-thirdcookie.github.io`

## Copyright

- **Comic content** — © Let His Death Be A Warning / its owners. All rights reserved.
- **Real3D Flip Book** — licensed to Brittany / Third Cookie LLC. Vendor code is included for deployment purposes only and is governed by the vendor's license terms; not freely redistributable.
- **Integration code** (HTML/CSS/JS specific to this deployment) — © Third Cookie LLC.

This repository is public to enable GitHub Pages hosting on the free plan. Public visibility does NOT grant rights to copy, reuse, or redistribute the contents.

---

Built and maintained by [Brittany](https://github.com/brittany-thirdcookie) at [Third Cookie LLC](https://thirdcookie.com).
Related: [`let-his-death-be-a-warning`](https://github.com/brittany-thirdcookie/let-his-death-be-a-warning) (private — Webflow custom code for the main LHDBAW site).
