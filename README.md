# Leaderato — Website

Premium marketing site for **Leaderato** — *Unlock The Leader Within.*
Built directly from the Leaderato Brand Identity System.

> "We do not teach leadership. We hold a standard."

## Stack

Zero-build static site — plain HTML, CSS, and vanilla JS. No dependencies, no
tooling. Host it anywhere (Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3).

```
├── index.html        # Home — hero, mission, founder, programs, method, pillars, audience, CTA
├── about.html        # The Founder (Yigal Adato) + the Ten Standards ethos
├── programs.html     # Academy, Unlock The Leader (10 keys), keynotes, org programs
├── contact.html      # Contact form + inquiry routing
├── css/styles.css    # Full design system (tokens, components, responsive)
├── js/main.js        # Sticky nav, mobile menu, scroll reveal, animated counters
└── assets/
    ├── shield.svg    # Shield monogram mark
    └── favicon.svg   # Favicon
```

## Brand system (encoded in `css/styles.css`)

| Token | Value | Use |
|-------|-------|-----|
| Leaderato Black | `#000000` | Primary background |
| Ink Black | `#0A0A0A` | Panels |
| Activated Gold | `#E9A93A` | Accent |
| Deep Gold | `#C8881C` | Gold shade |
| Soft Gold | `#F2C166` | Gold highlight |
| Warm Cream | `#F5F0E6` | Warm neutral |
| Pure White | `#FFFFFF` | Text |

**Typography** — the brand uses *Biondi Sans* (display) and *Avenir Next* (body),
both commercial fonts. This site uses their closest open equivalents from Google
Fonts: **Sora** (display) and **Manrope** (body). To use the licensed brand
fonts, self-host the `.woff2` files and swap the `--font-display` / `--font-body`
variables at the top of `styles.css`, then remove the Google Fonts `<link>`.

**Signature devices carried from the deck:** ★ eyebrow markers, `//` separators,
numbered `01 / 02` lists, thin gold rules under labels, and big uppercase
headlines with a single word in gold.

## Notes / next steps

- **Logo:** `assets/shield.svg` is a faithful geometric rebuild of the shield
  monogram. Replace it with the official vector when available (drop-in swap).
- **Forms:** The contact and newsletter forms currently acknowledge on the
  front end only. Wire them to a backend or a service (Formspree, Netlify Forms,
  your CRM) by pointing the `<form>` `action`/handler at your endpoint.
- **Social links** in the footer are placeholders (`#`) — add real URLs.
- **Domain:** built for `www.leaderato.com`. Add a `CNAME` file if deploying to
  GitHub Pages.

## Local preview

Any static server works, e.g.:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
