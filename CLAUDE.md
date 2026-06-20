# Visionary Painters LLC — Landing Page

Single-page HTML landing page for Visionary Painters LLC, Rochester NY. Fully self-contained — no build step, no dependencies, no frameworks. Drop `index.html` on any static host and it works.

## File structure

```
index.html   — the entire site (CSS + HTML + JS in one file, ~1MB due to base64 photos)
```

## How to preview

Open `index.html` directly in any browser. No server needed.

## Design system

| Token | Value | Role |
|---|---|---|
| `--orange` | `#EA6A0A` | Hero, CTAs, accents |
| `--navy` | `#1E3A5F` | Primary buttons, trust bar, process section |
| `--surface` | `#FAF8F5` | Page background |
| `--ink` | `#1A1108` | Primary text, footer |

- Display font: **Fraunces** (Google Fonts) — italic 700/800 for headlines
- Body font: **Inter** (Google Fonts) — 400/500/600/700

## Page sections (in order)

1. Nav — fixed dark bar, logo + links + phone + CTA
2. Hero — orange, headline, sub, CTA, 3 trust pills
3. Trust Bar — navy, 4 items (Licensed & Insured, Premium Quality, Affordable Pricing, SW Partner)
4. Services — 6 cards with logo-color hover accents
5. Before & After Gallery — 3 pairs with real base64-embedded photos
6. Process — navy, 3 steps
7. Service Areas — 11 chips (Monroe County)
8. Estimate CTA — orange, contact info left + form right
9. Footer — dark, logo + links + copyright

## Contact / business info

- Phone: (585) 802-1584
- Email: visionarypainters2023@gmail.com
- Instagram: @visionary_painters_llc
- Facebook: https://www.facebook.com/share/1HMiDfzHgX/
- Location: Rochester, NY — Monroe County

## What still needs doing

- **Form backend** — currently simulates submit with `setTimeout`. Replace with Formspree/Netlify Forms/EmailJS fetch call in the `form.addEventListener('submit', ...)` handler in `<script>`
- **Mobile hamburger menu** — nav links hide at ≤960px with no replacement; needs a drawer/toggle
- **Reviews section** — placeholder pending real customer reviews from Mark
- **Domain** — TBD
- **Logo file** — text-only logo in nav; PNG not embedded

## Gallery photos

All 6 photos embedded as base64 JPEG (resized to 800px wide). To replace: swap the `src` on the relevant `<img>` tag with a new base64 string or an external URL.

| Card | Before alt | After alt |
|---|---|---|
| Exterior 1 | Before — Exterior Painting | After — Exterior Painting |
| Interior | Before — Interior Painting | After — Interior Painting |
| Exterior 2 | Before — Exterior Painting | After — Exterior Painting |
