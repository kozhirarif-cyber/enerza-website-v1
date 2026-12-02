# Enerza Corporation — Website

A static, six-page corporate website. No build step, no dependencies, no framework.
Open `index.html` in a browser, or upload the whole folder to any web host.

---

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — hero, three divisions, feature sections, differentiators, FAQ |
| `about.html` | Company, mission & vision, operating principles, process, HSE, HQ |
| `products.html` | Fuel Oil, HSFO, Gasoline + quality assurance |
| `trading.html` | Supply chain coordination, cargo management, storage & terminals, risk |
| `consultancy.html` | Strategy advisory, compliance guidance, technical support, engagement models |
| `contact.html` | Contact details, enquiry form, headquarters |

## Structure

```
assets/
  css/fonts.css    Gira Sans, subset to Latin and embedded as base64
  css/enerza.css   Design system — tokens, layout, components, motion
  js/enerza.js     Sticky nav, mobile drawer, scroll reveals, counters,
                   accordion, card glow, hero parallax, form handling
  fonts/           Gira Sans WOFF2 subsets (Thin 200 / Book 400 / Bold 700)
  img/             Photography, optimised for web
  logo/            Brand lockups and mark, as SVG
favicon.svg, favicon-32.png
```

## Brand

Taken from the supplied guidelines (`Logo/Colour-Typography.pdf`).

| Token | Value | Use |
|---|---|---|
| `--navy` | `#003366` | Primary brand navy |
| `--navy-deep` | `#002447` | Deep navy, gradients |
| `--orange` | `#FF6600` | Accent, calls to action |
| `--graphite` | `#555555` | Brand neutral |
| `--green` | `#3FA34D` | Secondary — success states |
| `--silver` | `#C0C0C0` | Secondary neutral |

Typeface is **Gira Sans** throughout, in three weights. The fonts are embedded
as base64 in `fonts.css` so the brand typeface renders even when a page is
opened directly from disk (`file://`), where browsers block external font files.
If you would rather load them as files, the WOFF2 subsets are in `assets/fonts/`
— swap the `src` in `fonts.css` for `url('../fonts/GiraSans-Book.woff2')` etc.

## Before going live

1. **Connect the enquiry form.** `contact.html` contains a working front-end form
   that validates input and shows a confirmation, but does not send anything.
   Point it at your mail handler, form service or CRM endpoint — the handler is
   the `data-demo-form` block near the bottom of `assets/js/enerza.js`. Remove the
   note under the submit button once it is connected.
2. **Update the social links.** The footer icons currently point at the platform
   home pages; replace the `href` values in each page's footer with your profiles.
3. **Legal pages.** `Legal`, `Privacy` and `Cookies` in the footer are placeholders (`#`).
4. **Open Graph image.** `og:image` points at `assets/img/hero-terminal.jpg` with a
   relative path; make it an absolute URL once the domain is known.
5. **Structured data.** Each page carries JSON-LD `Organization` markup in `<head>`
   with the company's address and contact details — update if anything changes.

## GitHub Pages

This repository deploys the static site to GitHub Pages whenever changes are pushed
to `main`. Enable GitHub Pages with **GitHub Actions** as the build and deployment
source in the repository settings.

## Notes

- Responsive from 320px up; verified at 390px and 1440px.
- Respects `prefers-reduced-motion` — all animation is disabled for users who ask for it.
- Keyboard accessible: skip link, visible focus rings, ARIA on the menu and accordion.
- Total page weight is roughly 3.3 MB across the whole site, images included.
