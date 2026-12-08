# Epic Luminaries — Landing Page

Draft landing page for **Epic Luminaries**, a multi-faith AI app: talk with 45 of history's greatest minds. A product of LofiStack.

**🔗 Live site: https://sayan30082000.github.io/Epic-Luminaries/**

## Purpose

This site is the front door to Epic Luminaries. It gives visitors one clear promise, *wisdom from every faith, in conversation*, and leads them to **Start free**.

It is for people who want to:

- **Converse** with 45 figures from history, from the Buddha to Marie Curie, by voice or text
- **Remember** someone they have lost through a private memorial

Along the way, the page builds trust before asking for anything: it shows how the app works and what a conversation feels like, explains how every faith is treated with equal respect and how personal data stays private, and states the plans and prices up front.

## What's here

| File | What it is |
|---|---|
| `index.html` | The landing page — one page plus its self-hosted font in `assets/fonts/`. Open it in a browser. |
| `assets/og-image.jpg` | The 1200×630 picture shown when the site is shared (its source is `assets/og/og-card.html`) |
| `sitemap.xml`, `robots.txt` | The pages meant for search, and crawler rules (robots.txt works once the site has its own domain) |
| `PRODUCT.md` | Product facts the design follows: users, purpose, brand commitments, evidence |
| `DESIGN.md` | The visual system: colours, type, components and rules (with `.impeccable/design.json`) |
| `Epic Luminaries - Landing Page Structure.docx` | Short structure doc: purpose, page structure, brand |
| `lofistack-brand-guideline.md` | Earlier brand notes (LofiStack fonts and components) |

## Features

- **"Reliquary of Luminaries" design:** every Luminary kept like a treasure in gold-rimmed velvet niches, on black and gold only
- **The reliquary wheel:** 12 Luminaries in gold medallions turn around a glass centre window; each comes forward in turn, or click any one to bring them forward, and their card below is ringed in gold
- Sections: hero wheel, Luminaries gallery with filters, one pinned "journey" section that shifts through how it works, a sample conversation, memorials and our promise as you scroll, pricing as a curved 3D plan carousel that turns every 2 s, each turn taking 0.5 s (with a monthly/yearly switch), FAQ, footer (opening with the "Begin your first conversation." call to action)
- One galaxy background behind every section: drifting gold nebula, twinkling stars and shooting stars
- A 3D gold footer wordmark: raised gold lettering that tilts toward the pointer, sways gently on its own and catches a slow sweep of light
- In the footer, "The Eternal Wisdom" (Three.js + GSAP ScrollTrigger), with the footer details on its left and right (stacked under it on phones): drawn like the classic atom diagram: an engraved gold sphere is the nucleus, centred on screen at the end of the page, with three long elliptical gold orbits crossing round it at 60° (one upright, two diagonal) that never cross the nucleus, all turning together and timed so no two portraits ever overlap, that carry 12 Luminaries in round gold frames like electrons (9 on phones), with thousands of gold stars, soft bloom, mouse parallax and a scroll-driven camera. Phones and weaker devices get fewer particles and no bloom, reduced motion gets one still frame, and without WebGL a CSS gold sphere stands in
- Responsive down to 320px phones, with a menu button below 960px for the section links and Sign in
- Footer pages in the same style (`assets/page.css`): `about.html`, `help.html`, and draft `privacy.html`, `terms.html`, `refund.html` (marked as drafts, with the points still to confirm highlighted)
- **Try it with your voice** (`#try`, linked in the header): pick a free Luminary (Buddha, Marcus Aurelius, Lao Tzu, Marie Curie), tap a question or ask out loud, and hear a prepared answer read by the browser's own voice while the gold medallion listens, thinks and speaks. A preview with prepared answers, no AI: asking out loud first explains what happens, then uses the browser's speech recognition and matches the words to the nearest answer; browsers that cannot listen hide the button
- A playable sample conversation (Marcus Aurelius, Lao Tzu, Marie Curie): the Luminary's gold medallion shows four states drawn on a small canvas (idle glow, listening rings, thinking sparks, speaking ring of ticks) while the lines appear word by word. It is scripted: no microphone, no live AI, and it says so. It plays once by itself when it comes into view; reduced motion gets whole lines and still frames
- Link previews and search: Open Graph and X/Twitter card tags with a share image on every page, a canonical address, structured data (organisation, website, and the app with its real plans and prices, no ratings), a sitemap; the draft policy pages are kept out of search until they are final
- Real portraits from the live app
- Plain, specific headings and copy: the gold italic phrase is kept for the hero headline only, and engraved capitals for buttons and the logo only

## Run locally

No build step. Open `index.html`, or serve the folder:

```
npx serve .
```

## Before launch

Confirm the app links in the `APP` object at the bottom of `index.html` (the sign-up route is still a placeholder) and the final plan names, contact email and footer pages.

## Deployment

Hosted on GitHub Pages. On every push to `main`, the workflow in `.github/workflows/pages.yml` copies `main` to the `gh-pages` branch, which GitHub Pages serves at https://sayan30082000.github.io/Epic-Luminaries/.
