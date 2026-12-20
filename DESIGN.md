---
name: The Cakery — Bolos de família — design system
based_on: Airbnb DESIGN.md (https://getdesign.md/airbnb/design-md)
colors:
  choc: #5A3528 (chocolate — primary)
  choc-active: #43271D
  pink: #E8A5A8
  pink-soft: #FBE6E3
  blush: #F6D3D1
  canvas: #FFF8F5
  ink: #3A2620
typography: DM Serif Display (italics) + DM Sans
---

## Concept
**A vitrine** — arched hero photo, a Fatia/Bolo inteiro switch with a sliding pill that swaps every price with a soft number transition, 'bolo da semana' band, brunch duo, the family trio. Live open/closed status; footer notes it's ready for thecakery.pt.

## Kept from Airbnb
Photo-first cards, soft generous radii, one warm accent, pill controls, single soft shadow.

## Changed
- Palette taken from the client's own brand/Instagram, accent checked for WCAG AA with white text.
- Font substitutes chosen for the client's tone (open-source, Google Fonts).

## Motion (shared `motion.js`, GSAP 3 + ScrollTrigger)
- Load: headline lines rise from a mask (1.05s, power3.out, 90ms stagger); hero photo un-clips from the bottom while settling 1.16→1; intro items fade up 22px.
- Scroll: fade + 28px rise once; groups cascade at 90ms; gentle parallax ≤ 8%; scroll-lit words where marked.
- Hover: image zoom ≤ 1.05, ≤ 4px lift, underline draws.
- No bounce, no spin, no scroll-jacking. Fully disabled under `prefers-reduced-motion` (add `?motion` to the URL to preview anyway). The page is complete if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Dark chocolate #2B140C · cherry #E3173E · white. No beige, cream or pastel backgrounds.
- **Typography:** Abril Fatface + DM Sans.
- **Slogan policy:** only the client's own words from Instagram. None → their bio line "Bolos por encomenda" as a plain descriptor.
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — Instagram colours, current
- **Palette (from @thecakery_pt):** porcelain cobalt #064A95 (logo + highlight) / navy #04294F · red #C8102E (their Christmas bows) · porcelain light blue #B8D6FD on dark · white. Replaces chocolate + cherry.
- Typography, layout and slogan policy unchanged from v3.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; motion.js v6 (rAF nav, diffed word reveal, force3D, scrub .4 parallax, layers released after reveals).
