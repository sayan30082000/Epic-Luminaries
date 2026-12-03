# LofiStack Brand Guideline (as applied to Epic Luminaries)

Source: https://lofistack.com/ — tokens read from the live site's CSS on 2026-12-02.
Epic Luminaries is a LofiStack product, so its landing page (`index.html`) uses this system.

> **Update 2026-12-03 — colours now follow the Epic Luminaries app, not LofiStack.**
> The landing page keeps LofiStack's fonts, buttons and layout patterns, but its colours are the app's
> black and gold. Dark is the default theme; the theme button switches to a cream-and-gold light theme.
> The LofiStack purple palette in the "Colour" section below is kept for reference only.
>
> | Role | Dark (default) | Light |
> |---|---|---|
> | Background | #050508 | #FAF6EC |
> | Alternate background | #0B0B10 | #F3ECDC |
> | Card | #111117 | #FFFFFF |
> | Text | #F5F0E6 (cream) | #16120A |
> | Body text | #CFC6B4 | #4A4234 |
> | Accent, buttons | **#D4A84B** (gold), dark text #140F04 | #9C6F16 (deep gold), cream text |
> | Hover | #E6C06A | #6E5110 |
> | Decorative gold (rings, stars, glows) | #D4A84B | #C99A3C |
> | Spark (tiny dots) | #00D4FF (cyan) | #0097B8 |
> | Memorials band (both themes) | #0B0905 with a gold glow, gold #E2BE6A accent words | same |

## Colour (LofiStack, for reference)

### Brand
| Token | Hex | Use |
|---|---|---|
| `--brand-primary` | **#4914AF** | Primary buttons, links, accent words, section labels |
| `--brand-deep` | #351366 | Deep bands (Memorials section), hover on primary |
| `--brand-secondary` | **#B595FF** | Lilac: outlines, outlined numbers, highlights; primary colour in dark theme |
| `--brand-soft` | #EADAFF | Soft tints, gradient stops |
| `--brand-lilac` | #CAA7E3 | Decorative accents |
| `--brand-spark` | #0FA8A5 | Teal spark: tiny highlights only (live dots, "free" states) |

### Neutrals — light theme (LofiStack default)
| Token | Hex | Use |
|---|---|---|
| `--lofi-bg` | #F7F6FA | Page background (lavender paper) |
| `--lofi-bg-deep` | #F1EFF6 | Alternate section background |
| `--lofi-surface` | #FFFFFF | Cards |
| `--lofi-ink` | #1D1927 | Headings, primary text |
| `--lofi-ink-soft` | #4A4458 | Body text |
| `--lofi-muted` | #8A8497 | Small labels, captions |
| `--lofi-line` | #1D19271A | Hairline borders (ink at 10%) |

Section gradient used on the site: `#F7F6FA → #F1EFF6 → #EDE6FF → #E4D9FA → #EFEAF9`.

### Dark theme (derived — LofiStack uses a near-black band for "Moments")
| Role | Hex |
|---|---|
| Background | #0E0C14 |
| Alternate background | #15121D |
| Card | #1A1624 |
| Text | #F5F5F5 |
| Body text | #C9C3D6 |
| Muted | #8A8497 |
| Hairline | #FFFFFF1A |
| Primary (buttons, accents) | #B595FF with #1D1927 text |

## Typography
| Role | Font | Notes |
|---|---|---|
| Headings & body | **Space Grotesk** 400/500/600/700 | Headings 600, tight tracking (−0.03em); H2 ≈ 44px |
| Labels, buttons, data | **JetBrains Mono** 400/500 | 11–12px, UPPERCASE, letter-spacing ~0.12em |
| Accent words | **Instrument Serif** *italic* | One or two words per heading in brand purple: "Innovation, *met with precision*." |

## Components & patterns
- **Section labels:** mono, uppercase, in brackets — `[ 01 - HERO ]`, `[ 03 - FEATURES ]` — plus a smaller eyebrow above the H2 ("WHAT WE DO").
- **Buttons:** full pill (radius 9999px), mono uppercase 12px, padding 11px 18px, trailing arrow →.
  - Primary: solid #4914AF, white text.
  - Secondary: transparent with 1px ink outline.
  - Tag pill: lilac outline, purple text ("LIMITED-TIME OFFER", "DEALS").
- **Cards:** white surface, 1px hairline, radius 20–24px, flat (no heavy shadows).
- **Numbers:** big outlined numerals in lilac (`01`, `02`, `03`), and stat blocks: big number + tiny mono label ("100+ APPS SHIPPED").
- **Texture:** subtle 1px dot grid; soft lavender gradients.
- **Signature:** giant outlined wordmark across the footer.
- **Logo:** `https://lofistack.com/lofistack_dark_nav.png` (dark version only on the site; inverted for dark theme).

## Voice
Short, confident, plain: "The stack you build on." · "Real people. Real problems. Solved." · "One call, no deck, no discovery invoice."

## Epic Luminaries' own signature elements (don't copy LofiStack's)

Decided 2026-12-02: take LofiStack's **colours, fonts and buttons**, but **not** its signature decorations. The left column below must not appear on the Epic Luminaries page.

| LofiStack signature — do NOT use | Epic Luminaries replacement — theme: light, stars, scripture |
|---|---|
| `[ 01 - HERO ]` bracket labels with a long gradient rule | **Chapter mark**: roman numeral (Instrument Serif italic) in a glowing lilac halo pill, then a short mono label and a twinkling ✦ — e.g. *III* SACRED TEXTS ✦ |
| Big outlined numerals `01 02 03` | **Halo icons** (book, speech bubble, candle) in a soft glowing circle; steps use glowing serif roman numerals *I II III* |
| Uniform 1px dot grid | **Scattered starfield** of uneven lilac/purple stars fading downward |
| Giant outlined wordmark (LOFISTACK) in the footer | **"Epic Luminaries" wordmark**: "Epic" in solid Space Grotesk + "Luminaries" in Instrument Serif italic filled with a purple→lilac→light gradient, with a light glow rising from below and the bottom fading into the page edge |

## How Epic Luminaries keeps its own identity inside this system
- Product logo (gold emblem GIF) stays in the nav and footer, **decided 2026-12-02: keep it gold, no purple version**. "A product of LofiStack" + LofiStack logo in the footer.
- The four scripture accent colours stay as **content colours** only (Bhagavad Gita #FF6B35, Quran #00875A, Bible #4A69BD, Dhammapada #A63D40).
- The old gold/near-black/cyan palette is replaced by the LofiStack palette above.
