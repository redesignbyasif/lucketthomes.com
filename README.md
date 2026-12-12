# Luckett Homes — Premium Homepage

A custom-built, mobile-first, GitHub Pages-ready homepage for **Luckett Homes — Build &amp; Renovation**, a residential &amp; commercial construction and renovation contractor in Ridgeland, Mississippi.

Live demo: see **GitHub Pages** (enable **Settings → Pages → Deploy from branch → main / root**).

## Highlights
- Premium editorial design with the brand's own identity (logo, black & royal-blue palette)
- Mobile-first responsive layout (360px → 1440px+)
- Original site assets (logo + on-site photography), optimized WebP/PNG
- Vanilla HTML5 / CSS3 / JavaScript — no frameworks, no build step
- Accessible, semantic HTML — skip link, landmark structure, ARIA-aware mobile menu
- Animated stats, reveal-on-scroll, active-nav tracking, scroll-to-top

## Project structure

```
index.html          # Homepage
css/style.css       # All styles (CSS custom properties, mobile-first)
js/script.js        # All interactions (vanilla JS)
assets/
  logo/             # Favicon + brand logo (transparent PNG)
  images/           # Optimized WebP imagery
.nojekyll           # GitHub Pages: skip Jekyll processing
```

## Brand

- **Business:** Luckett Homes — Build &amp; Renovation
- **Primary services:** New home construction, new home design, interior &amp; exterior painting, bathroom &amp; kitchen renovation, roofing, flooring, countertops, HVAC, pressure washing, driveway &amp; parking lot installation, residential &amp; commercial demolition
- **Located:** 608 HWY 51 Suites F, Ridgeland, MS 39157
- **Phone:** 601-813-8335 · 601-862-8527
- **Email:** AR@LUCKETTHOMESLLC.COM

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Notes

This is a design/redesign demo. It is marked `noindex, nofollow` so it will not compete with the original site in search results.
