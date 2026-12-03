# Epic Luminaries — Landing Page

Draft landing page for **Epic Luminaries**, a multi-faith AI app: read the Bhagavad Gita, Quran, Bible and Dhammapada with AI context, and talk with 45 of history's greatest minds. A product of LofiStack.

**🔗 Live site: https://sayan30082000.github.io/Epic-Luminaries/**

## Purpose

This site is the front door to Epic Luminaries. It gives visitors one clear promise, *wisdom from every faith, in conversation*, and leads them to **Start free**.

It is for people who want to:

- **Read** the Bhagavad Gita (Hinduism), Quran (Islam), Bible (Christianity) and Dhammapada (Buddhism) with a translation and AI context beside every verse
- **Converse** with 45 of history's great minds (saints, scientists, poets and leaders) by voice or text
- **Remember** someone they have lost through a private, gentle memorial

Along the way, the page builds trust before asking for anything: it shows how the app works and what a conversation feels like, explains how every faith is treated with equal respect and how personal data stays private, and states the plans and prices up front.

## What's here

| File | What it is |
|---|---|
| `index.html` | The landing page — one self-contained file. Open it in a browser. |
| `Epic Luminaries - Landing Page Structure.docx` | Short structure doc: purpose, page structure, brand |
| `lofistack-brand-guideline.md` | Colours, fonts and components, plus Epic Luminaries' own visual elements |

## Features

- 14 sections: hero, faith strip, sacred-text reader, Luminaries gallery with filters, how it works, sample conversation, memorials, promise, pricing (monthly/yearly), FAQ, final call to action, footer
- Black-and-gold theme on one galaxy background: drifting gold nebula, twinkling stars and shooting stars behind every section
- Responsive down to phone width
- Real portraits and scripture data from the live app

## Run locally

No build step. Open `index.html`, or serve the folder:

```
npx serve .
```

## Before launch

Confirm the app links in the `APP` object at the bottom of `index.html` (the sign-up route is still a placeholder) and the final plan names, contact email and footer pages.

## Deployment

Hosted on GitHub Pages. On every push to `main`, the workflow in `.github/workflows/pages.yml` copies `main` to the `gh-pages` branch, which GitHub Pages serves at https://sayan30082000.github.io/Epic-Luminaries/.
