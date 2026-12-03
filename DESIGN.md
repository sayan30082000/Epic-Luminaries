---
name: Epic Luminaries
description: A multi-faith AI app by LofiStack, presented as a reliquary cabinet under a night sky.
colors:
  velvet: "#050508"
  well: "#0B0A0D"
  well-2: "#111015"
  gold: "#D4A84B"
  gold-old: "#8A6A22"
  gold-hi: "#F0D48A"
  cream: "#F5F0E6"
  ink-soft: "#CFC6B4"
  muted: "#A1977F"
  rule: "#D4A84B59"
  rule-soft: "#D4A84B2E"
  plate-ink: "#1A1205"
  star-gold: "#E2BE6A"
  scripture-saffron: "#FF6B35"
  scripture-emerald: "#00875A"
  scripture-lapis: "#4A69BD"
  scripture-garnet: "#A63D40"
typography:
  display:
    fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(42px, 5.7vw, 76px)"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(30px, 4.2vw, 48px)"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.03em"
  headline-accent:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontWeight: 400
    letterSpacing: "-0.005em"
  title:
    fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  lead:
    fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "17.5px"
    fontWeight: 400
    lineHeight: 1.6
  engraved-title:
    fontFamily: "Cinzel, Trajan Pro, Georgia, serif"
    fontSize: "15px"
    fontWeight: 700
    letterSpacing: "0.12em"
  label:
    fontFamily: "Cinzel, Trajan Pro, Georgia, serif"
    fontSize: "12.5px"
    fontWeight: 700
    letterSpacing: "0.14em"
  quote:
    fontFamily: "Noto Serif, Georgia, Times New Roman, serif"
    fontSize: "21px"
    fontWeight: 400
    lineHeight: 1.55
  quote-small:
    fontFamily: "Noto Serif, Georgia, Times New Roman, serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.6
  original-script:
    fontFamily: "Noto Serif Devanagari, Noto Naskh Arabic, Noto Serif, serif"
    fontSize: "29px"
    fontWeight: 500
    lineHeight: 1.7
  data:
    fontFamily: "JetBrains Mono, ui-monospace, Menlo, Consolas, monospace"
    fontSize: "11px"
    fontWeight: 400
    letterSpacing: "0.04em"
  price:
    fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "42px"
    fontWeight: 600
    letterSpacing: "-0.04em"
    fontFeature: "tnum"
rounded:
  tag: "2px"
  plate: "3px"
  niche: "4px"
  arch: "140px"
  full: "50%"
spacing:
  gutter: "20px"
  gap-tight: "10px"
  gap: "18px"
  gap-wide: "52px"
  section: "88px"
  container: "1180px"
components:
  button-plate:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.plate-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.plate}"
    padding: "12px 22px"
    height: "46px"
  button-line:
    backgroundColor: "transparent"
    textColor: "{colors.gold}"
    typography: "{typography.label}"
    rounded: "{rounded.plate}"
    padding: "12px 22px"
    height: "46px"
  button-line-hover:
    backgroundColor: "#D4A84B14"
    textColor: "{colors.gold-hi}"
  button-small:
    padding: "9px 16px"
    height: "38px"
  chip:
    backgroundColor: "transparent"
    textColor: "{colors.ink-soft}"
    typography: "{typography.label}"
    rounded: "{rounded.plate}"
    padding: "8px 16px"
    height: "40px"
  chip-pressed:
    backgroundColor: "#D4A84B14"
    textColor: "{colors.gold-hi}"
  nav-link:
    textColor: "{colors.ink-soft}"
    typography: "{typography.label}"
  nav-link-hover:
    textColor: "{colors.gold}"
  niche:
    backgroundColor: "{colors.well}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.niche}"
    padding: "30px 26px 26px"
  plaque:
    backgroundColor: "{colors.velvet}"
    textColor: "{colors.cream}"
    typography: "{typography.engraved-title}"
    rounded: "{rounded.plate}"
    padding: "8px 18px 7px"
  badge-free:
    backgroundColor: "{colors.velvet}"
    textColor: "{colors.cream}"
    rounded: "{rounded.tag}"
    padding: "4px 10px"
  badge-premium:
    backgroundColor: "{colors.velvet}"
    textColor: "{colors.gold}"
    rounded: "{rounded.tag}"
    padding: "4px 10px"
---

# Design System: Epic Luminaries

## Overview

**Creative North Star: "The Reliquary of Luminaries"**

The whole page is one reliquary cabinet standing under a night sky. A fixed galaxy (velvet black, a faint gold-and-amber nebula, a hand-drawn star field) sits behind everything; on top of it, every Luminary and every scripture is kept like a treasure in a recessed velvet niche framed by a thin gold bezel. Gold is engraved, not painted: it arrives as hairline rules, double-ring bezels, inscriptional capitals and selected states. The one place gold becomes solid metal is the gold-leaf plate on the free-start action.

The signature object is the reliquary wheel: an engraved gold ring with tick marks, small bezelled medallions orbiting a large glass oculus, and an engraved name plaque under it. The wheel turns slowly and brings each Luminary into the oculus in turn; a visitor can bring any of them forward, and the Luminaries shelf marks the same figure as lit. It is the one authored moment of motion. Sections do not animate in, nothing bounces, and the cabinet is read top to bottom, drawer by drawer, with a drawer-pull divider between each.

Density is calm and generous: one centred column at most 1180px wide, wide section padding, two-column splits that collapse to one. This is a black-and-gold world only. There is no light theme and no theme toggle, and LofiStack's purple palette and signature decorations are not used here.

**Key Characteristics:**
- Velvet black, engraved gold, cream: three inks, plus the four scriptures' own marker colours.
- Galaxy background fixed behind the whole page.
- Recessed velvet niches with a gold lip instead of floating cards; depth from stacked rings, never blurred drop shadows.
- Inscriptional capitals (Cinzel) for plaques, buttons, nav and engraved titles; Space Grotesk for headings and body.
- The rotating reliquary wheel is the hero and the single authored motion; on phones it comes first.
- The gold animated logo always sits on a dark round medallion with a gold bezel.

## Colors

A night-cabinet palette: near-black velvet, one family of golds used as line and leaf, and warm cream type.

### Primary
- **Gilt Gold** (#D4A84B): the engraved line of the whole system: bezels, 1px frames on selected states, focus rings, drawer-pull rims, the wheel ring, plan names, vow titles, accent words in headings, list stars and the anchor of the gold-leaf plate. Also the `::selection` fill.
- **Highlight Gold** (#F0D48A): hover and pressed text on gold-lined controls (outline button hover, pressed chip, billing switch, FAQ question hover) and the hover rim of a wheel medallion.
- **Old Gold** (#8A6A22): the dim gold of things that recede: the inner bezel of medallions, diamond separators in the stats inscription, and the scrollbar thumb.
- **Plate Ink** (#1A1205): the only text colour allowed on the gold-leaf plate.

### Tertiary
The four scripture markers. They belong to their scriptures, not to the interface, and appear only as markers: the book-spine bars on the scripture shelf, the colour bar in each scripture tab, the diamond in the reader header and the rule above the AI context.
- **Gita Saffron** (#FF6B35): Bhagavad Gita, Hinduism.
- **Quran Emerald** (#00875A): The Holy Quran, Islam.
- **Bible Lapis** (#4A69BD): The Holy Bible, Christianity.
- **Dhammapada Garnet** (#A63D40): The Dhammapada, Buddhism.

### Neutral
- **Velvet** (#050508): the page, the header (at 90% opacity), plaques, ribbons, medallion gaps and the gap ring inside every bezel.
- **Well** (#0B0A0D): the floor of every niche (reader, chat, plans, memorial card, charter, Luminary niches), usually at 90–95% opacity so the galaxy breathes through.
- **Deep Well** (#111015): the one step lighter than a niche floor; used only for the Luminary's reply bubble in the sample conversation.
- **Cream** (#F5F0E6): headings, names, verses, quotes, translations, prices and anything that must read first.
- **Soft Ink** (#CFC6B4): body copy, leads, nav links and resting chips and tabs.
- **Muted Parchment** (#A1977F): secondary text: micro-copy under buttons, sample notes, chapter counts, billing lines, footer legal.
- **Gold Rule** (#D4A84B at 35% alpha) and **Faint Gold Rule** (#D4A84B at 18% alpha): hairline dividers, niche frames, resting chip and tab outlines, section borders. Faint is the default divider; the stronger rule marks a hover or an inner bezel.
- **Star Gold** (#E2BE6A): galaxy only (stars and the shooting-star trail), alongside cream stars and a deep gold star tone.

`--gold-mid` (#B8862B) is declared in the token block but no rule references it; its value appears only inside the gold-leaf gradient and the deep star colour. It is recorded here as unused, not as a role.

### Named Rules
**The Three Inks Rule.** Velvet, gold and cream are the only inks. Every other neutral is a tint of one of them, and the four scripture colours are markers, never fills, text or backgrounds.

**The Engraved Gold Rule.** Gold is line, type and rim. A selected or pressed control gets a 1px gold line and at most an 8% gold wash (#D4A84B14); gold never becomes a filled panel.

**The Gold Leaf Is Earned Rule.** The gold-leaf plate is reserved for the free-start action (Start free, Begin free). Every other action, including paid plans, is an engraved outline.

**The Night Only Rule.** `color-scheme: dark`, theme colour velvet, no light theme and no toggle.

## Typography

**Display Font:** Space Grotesk (with Helvetica Neue, Arial)
**Body Font:** Space Grotesk (with Helvetica Neue, Arial)
**Engraved Font:** Cinzel, self-hosted (with Trajan Pro, Georgia)
**Quote Font:** Noto Serif (with Georgia, Times New Roman)
**Data Font:** JetBrains Mono (with ui-monospace, Menlo, Consolas)
**Accent Font:** Instrument Serif italic (with Georgia)

**Character:** A crisp modern grotesk carries the voice, inscriptional capitals engrave the plaques, and an upright book serif holds every quotation. Space Grotesk, Instrument Serif and JetBrains Mono are LofiStack's fonts and are pinned by the user; Cinzel and Noto Serif are this world's additions.

### Hierarchy
- **Display** (600, clamp(42px, 5.7vw, 76px), 1.08, -0.03em): the hero headline only; 34–42px on phones.
- **Headline** (600, clamp(30px, 4.2vw, 48px), 1.08, -0.03em): every section heading, balanced wrap; the closing call scales up to 60px.
- **Headline accent** (Instrument Serif italic 400, gold): the accent phrase inside a display or headline, set as `<em>`.
- **Title** (600, 18–20px, -0.02em): Luminary names, rail steps, the memorial care card, FAQ questions (18px).
- **Engraved title** (Cinzel 700, 15px, 0.12–0.14em, uppercase): plan names, vow titles, the wheel plaque name, scripture names on the shelf (14px, 0.06em, mixed case).
- **Body** (400, 16px, 1.6): running copy in Soft Ink; 15–15.5px inside niches. Leads run 17.5px at max 58ch; FAQ answers max 66ch.
- **Label** (Cinzel 700, 11.5–13px, 0.12–0.16em, uppercase): buttons, nav, chips, switch, badges, ribbons, the stats inscription, Luminary titles, "Start a conversation" links.
- **Quote** (Noto Serif 400, 21px, 1.55): verse translations; 15px in Luminary niches; 16px for the Luminary's chat replies. Always upright.
- **Original script** (Noto Serif Devanagari / Noto Naskh Arabic 500, 29px, 1.7): verses in Sanskrit and Arabic, Arabic right-to-left; Greek and Pali in Noto Serif at 23px.
- **Data** (JetBrains Mono 400, 10.5–11px, 0.04–0.06em): verse references, dates and eras, billing lines.
- **Price** (Space Grotesk 600, 42px, -0.04em, tabular figures): plan prices; all counts use tabular figures.

### Named Rules
**The Accent Word Rule.** Instrument Serif italic appears only as the gold accent phrase inside a heading (and the footer wordmark's second word). Never for quotes, body, labels or buttons.

**The Readable Verse Rule.** Quotes, verses and Luminary replies are set in upright Noto Serif at 400, never smaller than 15px and never in a thin italic display face. The user found the thin italic unreadable.

**The Mono Is Data Rule.** JetBrains Mono is for small data only: verse references, dates, billing lines. It does not carry words that are not data.

**The Inscription Rule.** Anything engraved (plaques, buttons, nav, plan and vow names) is Cinzel 700 in capitals with open tracking (0.12–0.16em). Section headings stay in Space Grotesk.

## Layout

A single centred column (max 1180px, 20px gutters) read as one vertical line of travel. Sections carry generous vertical padding (88px top, 96px bottom; the hero is tighter at 56/80, the closing call wider at 110/120). Between sections sits a drawer-pull divider: a gold hairline that fades out at both ends, with a small rounded pull at its centre.

Content sections use asymmetric two-column splits (roughly 0.9fr / 1.1fr or 1.1fr / 0.9fr, 48–52px gap) that collapse to one column at 900px. The hero is a 45/55 split: headline, lead, the plate and outline buttons and the engraved stats inscription on the left, the wheel (max 560px, square) on the right. At 900px and below the wheel moves above the headline and shrinks (420px, then min(300px, 80vw) at 600px), so the wheel is the first thing a phone shows.

Grids: the scripture shelf is four spines (2 at 760px, 1 at 480px); the Luminaries shelf is four arched niches (3 at 980px, 2 at 700px, then single-column horizontal rows with the portrait on the left at 560px); pricing is four niches (2 at 1020px, 1 at 560px). How-it-works is a gold rail with three round stations that turns vertical at 760px. The header is sticky, 72px tall; its section links hide at 960px and Sign in hides at 480px, leaving the logo and the Start free plate.

### Named Rules
**The Drawer Rule.** Sections are drawers in one cabinet: separated by a drawer-pull divider, never by background colour bands, and never animated in.

## Elevation & Depth

Depth is layered, not cast. Every raised or recessed object is built from stacked zero-blur rings: a 1px gold or gold-rule edge, a velvet gap, then a fainter inner ring. This reads as a bezel around a recessed velvet well. Nothing floats on a blurred drop shadow. The galaxy behind the page supplies the only atmosphere: a slowly drifting gold-amber nebula and a canvas star field.

### Shadow Vocabulary
- **Niche frame** (`box-shadow: 0 0 0 1px var(--rule), inset 0 0 0 5px var(--well), inset 0 0 0 6px var(--rule-soft)`): the default for every niche (reader, chat, plans, memorial card, charter, founding bar, Luminary niches) and the stats inscription.
- **Lit frame** (`box-shadow: 0 0 0 1px var(--gold), inset 0 0 0 5px var(--well), inset 0 0 0 6px var(--gold)`): the same niche with both rings in full gold; marks the "Most popular" plan and the Luminary currently in the oculus.
- **Bezel** (`box-shadow: 0 0 0 1px var(--gold), inset 0 0 0 3px var(--velvet), inset 0 0 0 4px var(--rule)`): plaques, the drawer pull, the memorial seal and rail stations (5/6px gaps on the larger knobs).
- **Logo medallion** (`box-shadow: 0 0 0 1px var(--gold), 0 0 0 3px var(--velvet), 0 0 0 4px var(--rule-soft)`): the round dark medallion behind the gold animated logo.
- **Plate bevel** (`box-shadow: inset 0 0 0 1px #FFF3C455, inset 0 0 0 5px #7A5A1A66`): the struck edge of the gold-leaf plate.
- **Oculus glass**: each medallion has a 2px gold border (3px in the oculus), an inner old-gold ring, a top-left glass highlight and an inner shade at the bottom edge.

### Named Rules
**The Bezel Not Shadow Rule.** Depth comes from 1px rings and velvet gaps with zero blur. If a shadow has a blur radius, it does not belong in this world (the oculus glass shading is the one inset exception).

**The Lit Frame Rule.** Emphasis is never a glow or a lift: the niche's inner ring turns full gold.

## Shapes

Engraved, nearly square corners on everything rectangular: 2px for tags (badges, ribbons, the "In the oculus" marker), 3px for plates (buttons, chips, tabs, plaques, the billing switch, the inscription), 4px for niches. Two shapes break the rectangle on purpose: the circle (wheel, medallions, logo medallion, rail stations, memorial seal, FAQ toggle) and the arch, the tall round-topped niche (140px top radius, 4px bottom) that holds each Luminary portrait and echoes a shrine alcove. On phones the arch becomes a small arched portrait (56px top radius) inside a square-cornered row. Small diamonds (squares rotated 45°) act as separators and markers.

## Components

### Buttons
Struck metal and engraved outline: two variants, one job each.
- **Shape:** engraved corners (3px), 46px tall, Cinzel 700 capitals at 13px with 0.14em tracking; an arrow icon nudges 3px right on hover.
- **Gold-leaf plate:** a five-stop gold-leaf gradient anchored on Gilt Gold, Plate Ink text, the plate bevel. Free-start action only. Hover brightens slightly (brightness 1.08); active dims (0.95).
- **Engraved outline:** transparent, Gilt Gold text, a 1px gold edge with a velvet gap and a faint inner ring. Hover adds an 8% gold wash and Highlight Gold text.
- **Small:** 38px tall, 11.5px label; used in the header and the founding bar.
- **Focus:** a 1.5px gold outline offset 4px, everywhere.

### Chips
- **Style:** transparent with a faint gold rule inset, Cinzel capitals at 12px in Soft Ink, 40px tall.
- **State:** hover strengthens the rule and turns text Cream; pressed (`aria-pressed`) gets a 1px gold line, an 8% gold wash and Highlight Gold text. The billing switch uses the same pressed treatment inside a gold-rule tray.

### Scripture tabs
A coloured spine bar (the scripture's marker colour) beside a small faith label and the scripture name in Cinzel. Resting: faint rule outline; selected: 1px gold line and a faint gold wash, text Cream. Arrow keys move between tabs.

### Cards / Containers (velvet niches)
- **Corner Style:** 4px (arched for Luminaries).
- **Background:** Well at 90–95% opacity.
- **Shadow Strategy:** the niche frame; the lit frame for emphasis (see Elevation & Depth).
- **Border:** none beyond the frame rings; internal dividers are 1px Faint Gold Rule.
- **Internal Padding:** 24–34px.
- **Ribbon / marker:** a velvet tag with a 1px gold edge, Cinzel capitals at 10–10.5px, straddling the top edge ("Most popular", "In the oculus").

### Navigation
Sticky velvet bar (90% opacity) with a faint gold rule beneath. The logo medallion plus the "Epic Luminaries" wordmark in Cinzel capitals on the left, section links in Cinzel capitals (12.5px, Soft Ink, gold on hover, no underline), then Sign in and the small gold-leaf Start free plate. Footer links reuse the same label style. Other links underline in gold on hover with a 1px line.

### The Reliquary Wheel (signature)
An engraved gold ring (two solid circles, one dotted, tick marks every 6° with majors every 30°) turning once every 80 seconds; small round medallions on the ring and one large glass oculus at the centre, each a portrait behind a gold bezel. Every 3.8 seconds the next Luminary glides into the oculus, a single sheen sweeps across it, and the engraved name plaque (name in Cream, title in Gold) fades up beneath. Clicking or tapping a medallion brings that figure forward; hovering or focusing the wheel pauses it; it stops when off screen. Under reduced motion nothing turns: figures swap only on click.

### Engraved Plaque
A velvet tablet with a gold bezel holding Cinzel capitals: used for the wheel's name plaque; the stats inscription is its framed inline sibling (gold numerals, diamond separators).

### Scripture Reader
A niche with a header line (marker diamond, faith and scripture name in Cinzel, verse reference in mono), the original verse in its own script, the translation in Noto Serif, and an AI context block under a rule in the scripture's colour, labelled with a star icon in gold Cinzel capitals.

### Drawer Pull
A gold hairline fading out at both ends with a small rounded velvet pull (bezelled) at the centre; the only section divider.

### Icons
A small drawn set (arrow, four-point star, heart) on a 24px grid with a single 1.6 stroke weight, round caps and joins, coloured gold.

## Do's and Don'ts

### Do:
- **Do** keep every surface on velvet (#050508) with the galaxy fixed behind the whole page.
- **Do** frame every content block as a recessed niche: 1px gold-rule edge, velvet gap, fainter inner ring.
- **Do** use the gold-leaf plate only for Start free / Begin free; every other action is the engraved outline button.
- **Do** mark the current or recommended item by turning the niche's inner ring full gold (the lit frame), and keep a visible marker of who is in the oculus.
- **Do** set quotes and verses in upright Noto Serif 400 at 15px or larger; set original scripture in its own script, Arabic right-to-left.
- **Do** set plaques, buttons, nav, plan and vow names in Cinzel 700 capitals with 0.12–0.16em tracking.
- **Do** keep the gold animated logo on its dark round medallion with a gold bezel.
- **Do** put the wheel first on phones and let it be the only authored motion; stop every animation under reduced motion.
- **Do** separate sections with the drawer-pull divider.

### Don't:
- **Don't** add a light theme, a theme toggle or any light surface.
- **Don't** use LofiStack's purple palette or its signature decorations.
- **Don't** use blurred drop shadows, glows or lifts for depth or hover; use rings and gaps.
- **Don't** fill a panel or card with gold; gold is line, type, rim and the one leaf plate.
- **Don't** use the scripture marker colours for anything but their scripture's markers, and don't rank or lead with one faith's colour.
- **Don't** set quotes or verses in Instrument Serif or any thin italic.
- **Don't** use JetBrains Mono for anything that is not small data (references, dates, billing lines).
- **Don't** animate sections in on scroll, and don't use bounce or overshoot easing.
- **Don't** float cards on the galaxy without a niche frame.
- **Don't** show an image of the Prophet Muhammad ﷺ.
