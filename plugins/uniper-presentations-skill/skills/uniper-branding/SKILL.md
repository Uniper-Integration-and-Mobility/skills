---
name: uniper-branding
description: Apply the Uniper Brand and Corporate Design Manual (Nov 2025) to any PDF, PowerPoint or HTML output — logo, colours, type, tagline, callouts, layout.
---

# Uniper branding (PDF · PowerPoint · HTML)

Source: *Uniper Brand and Corporate Design Manual – Basic elements, November 2025*.
Brand team: **brand@uniper.energy**. Any deviation from these rules needs their approval.

Use this skill whenever a deliverable is for Uniper or carries the Uniper name. Read the
**Core rules** first, then the section for the output format you are building.

---

## 1. Core rules (apply to every format)

### 1.1 One brand
- Uniper uses a **single-brand strategy**. Uniper is always the sender.
- **Never** combine the logo with a subsidiary, department, project or team name.
  Subsidiaries can appear in body text only.
- Co-branding (partner logos) is an exception and needs brand-team sign-off.
  When it is approved, Uniper keeps the prominent position (top-left on the title page).
  Partner logos can be no larger than the Uniper logo and sit outside its clear space.

### 1.2 Logo
- **Never redraw, recolour, trace, or recreate the logo** in SVG, CSS, shapes or text.
  Always use the official files bundled with this skill in `assets/logo/` (relative to this
  `SKILL.md`, i.e. `skills/uniper-branding/assets/logo/`), or from the Uniper media library:
  - `assets/logo/Uniper_Logo_Office_CO.png` – Uniper Blue logo, for white or light backgrounds (Office and web)
  - `assets/logo/Uniper_Logo_White.png` – white logo, for Uniper Blue or dark, calm backgrounds
  - Black-and-white logo: not bundled; get it from the Uniper media library if needed.
  - Use `.ai/.eps` (4C, SC, White) only for professional print (media library).
  - Embed the PNG files directly (for HTML, as base64 data URIs so the output stays self-contained).
- If the bundled logo files are missing and none has been supplied, **ask for it**. If you can't ask, leave a clearly
  labelled placeholder box ("Uniper logo – insert official file"). Don't invent a logo.
- Approved logo colours: Uniper Blue, white, black, grey (grey only for things like condolence letters).
- Clear space: the height of the "u" above and below, the width of the "u" on the left and
  the width of the "r" on the right. The official files already include this space, so
  never crop them.
- Placement:
  - **Documents and slides:** top-left. Height is between 1/12 and 1.5/12 of the page height.
  - **Ads, posters and covers:** top-left or top-right, fixed position.
- Don'ts: no stretching, rotating, outlining or fragmenting; nothing inside or touching the logo
  (no hats or icons); no busy backgrounds behind it; no accent-colour background behind the logo.

### 1.3 Tagline and the beating heart
- If the logo is on the page, use **"The beating heart of energy."**
- If the logo is not on the page, use **"Uniper. The beating heart of energy."**
- The tagline sits in the **bottom corner diagonally opposite the logo**:
  logo top-left → tagline bottom-right, and the reverse.
- The heartbeat line (frame or signet) is a brand asset. Use the official artwork from the
  media library or InDesign templates. If you don't have it, **omit it**. Don't draw your own ECG line.
- Heartbeat stroke widths for print: A0 12pt · A1 8.5pt · A2 6pt · A3 4pt · A4 3pt · A5/A6 2pt · A7 1.5pt.
- **Green Claims caution:** "Reliable. Flexible. And steadily greener." is sensitive under
  the EU Green Claims Directive. Don't use it as a headline without brand-team approval.

### 1.4 Colour palette

| Role | Name | Hex | RGB |
|---|---|---|---|
| **Primary** | Uniper Blue | `#0476D9` | 4 118 217 |
| Base | White | `#FFFFFF` | 255 255 255 |
| Secondary | Dark Blue 2 | `#00304F` | 0 48 79 |
| Secondary | Dark Blue 1 | `#005584` | 0 85 132 |
| Secondary | Light Blue 3 | `#68AFE1` | 104 175 225 |
| Secondary | Light Blue 2 | `#B0CFEE` | 176 207 238 |
| Secondary | Light Blue 1 | `#D3E4F6` | 211 228 246 |
| Accent | Green (sustainability, transformation) | `#007335` | 0 115 53 |
| Accent | Orange (energy, warmth) | `#EE7203` | 238 114 3 |
| Accent | Purple (innovation, change) | `#5F2176` | 95 33 118 |
| Accent | Brown (reliability, maturity) | `#572713` | 87 39 19 |

Accent tints, from 4 (darkest) to 1 (lightest):
- Green: `#408A53` `#74A479` `#A2C1A3` `#D1DFD0`
- Orange: `#F3903E` `#F7AE70` `#FBCAA1` `#FDE5D1`
- Purple: `#7A458B` `#9770A7` `#B79FC6` `#DACEE4`
- Brown: `#754733` `#956C5A` `#B69889` `#DAC9C0`

Illustration-only colours (not for general layout): Uniper Blue Dark 1 `#045FC0`,
Uniper Blue Dark 2 `#0448A6`, Red `#CA220E`, Light Red `#FF2C24`, Yellow `#FFDD00`, Neon Yellow `#F0F500`.

**How to weight colour**
- Uniper Blue and white always dominate. After those come the blues, then accents as small highlights.
- Use **no more than two accent colours per graphic element** (chart, infographic, callout set).
- Don't let the design look purely blue and white either. Add one or two accents for life.
- Use black and grey mainly for typography.
- For charts and diagrams, follow the illustration weighting:
  50–60% light tints of Uniper Blue (5–50%), 30–40% Uniper Blue or Dark Blue 2, 10–15% accents.
- Red and green may carry "incorrect" and "correct" meaning only, for example in training or safety material.

> Note: the manual's abstract-imagery page shows Uniper Blue as `#047609`. That's a typo.
> The correct value is `#0476D9`.

**Accessibility checks (WCAG 2.x contrast)**
- Uniper Blue on white is about 4.6:1. That passes AA for body text.
- Dark Blue 2 on white is about 13:1. That's the safest choice for long text.
- White on Orange is about 3.3:1. Use it only for large or bold text (≥ 18pt, or 14pt bold), such as callouts.
- White on Light Blue 3, 2 or 1 fails. Use Dark Blue 2 text on light blues.

### 1.5 Typography
| Use | Typeface |
|---|---|
| Everyday: PowerPoint, letters, memos, email, Word | **Arial** (system font) |
| Brand media: brochures, ads, posters, annual reports, **website**, social | **DIN Next** (DIN Next LT Pro; licensed through Monotype) |

- Weights: Bold for headlines and names, Light or Regular for supporting text.
- **No all-caps** styling (abbreviations are fine).
- Text is left-aligned and ragged-right. Centre only quotes and callout text.
- Type scale from the ad and brochure templates (A4):
  - Body 11pt, line height 140%
  - Subheadline 2× body, line height 120%. Use it only when the headline fits on one line.
  - Headline 5× body, line height 110%
  - Brochure headline 48/54pt; highlight text 17/21pt Light; quote 36/40pt Light;
    caption, table and info text 9/12pt; footnote 7/10pt Light
- Headline highlight: you may put **individual words** (not whole sentences) in a coloured
  text box using a secondary or accent colour.

### 1.6 Callouts (use sparingly)
- Shapes: a neutral rounded circle (primary), or a speech bubble pointing bottom-left or bottom-right (optional).
- Colours: Uniper Blue, Green, Orange or Purple only. Text is **white**, with no icons, no outlines and no extra fonts.
- Text fills about 80% of the shape with a 10% margin. Keep it short ("Visit us!", "Register now!").
- Use one callout style per piece of communication. Never attach a callout to the logo.

### 1.7 Icons
- Flat, single colour, rounded stroke ends, consistent stroke weight, minimal solid fills, no perspective.
- Colours: Uniper Blue or white, or one secondary or accent colour. Black only in special cases.
- Take icons from the media library or empower® Suite. New icons must come from the brand team.
  If you need a placeholder, use a simple rounded-stroke line icon and flag it as a placeholder.

### 1.8 Internal marking (teams, projects, platforms)
Internal entities **don't get their own logos**. Mark them with type only:
- Line 1: name in **Bold, Uniper Blue**
- Line 2 (optional): **Light**, in Dark Blue 2, Uniper Blue or one accent colour (no tints or gradients)
- Two lines maximum. An official Uniper icon may sit to the left.
- Don't use the Uniper logo here, and don't use badges, stickers or invented emblems.
- Internal markings are **for internal use only**.

Example:
**API Platform**
Azure API Management

### 1.9 Imagery
- Real photography: authentic, unposed, people at eye level, natural light, rich colour, modern technology with people in shot.
- Abstract imagery comes in four colour worlds: blue, blue + green, blue + orange, blue + purple. Use official media-library images only, because the manual asks people not to create their own interpretations.
- People in industrial settings must wear correct PPE. Model releases are required.
- If you have no approved image, use a solid Uniper Blue area or a placeholder rather than stock clip-art.

---

## 2. PowerPoint (.pptx)

1. **Prefer the official Uniper template** (empower® Suite in PowerPoint). If the user supplies a
   .potx or .pptx template, build on it and don't restyle it.
2. If there's no template, build to these rules:
   - 16:9 layout, **Arial** throughout. Title 28–36pt Bold, body 14–18pt, footnotes 9–10pt.
   - **Title slide:** Uniper Blue (`#0476D9`) background or a full-bleed approved image with a blue gradient.
     Put the **white** logo top-left, the title in white Bold with the subtitle or date in white Regular,
     and the tagline "The beating heart of energy." bottom-right.
   - **Content slides:** white background, headline in Uniper Blue Bold, body in Dark Blue 2 or black,
     a small Uniper Blue logo top-left (or leave it out if the template master has it),
     and the page number bottom-right.
   - **Section dividers:** Uniper Blue, Dark Blue 2, or one abstract colour-world image.
   - Charts: Uniper Blue first series, then Dark Blue 2, Light Blue 3, then at most two accents.
     No 3D, no gradients, no shadows.
   - Use one callout style across the deck.
3. When you build with python-pptx, set colours as `RGBColor(0x04,0x76,0xD9)` and similar, and
   set `font.name = "Arial"` explicitly on every run.
4. Never put a team logo on slides. Use internal marking (§1.8) for team or platform names.

## 3. PDF (reports, brochures, one-pagers)

- Format: **DIN A4 portrait** unless told otherwise.
- Grid: 12 columns, **6 mm gutters**, 6pt baseline. Margins: top 24 mm, bottom 24 mm,
  inside 20 mm, outside 12 mm (for single pages, use 20 mm left and 12 mm right).
- Typeface:
  - DIN Next for brand brochures and reports, but only if the font file is available and licensed.
  - Otherwise use **Arial** (or Helvetica or Liberation Sans as a metric fallback). Say which fallback you used.
- **Cover:** logo top-left (white on blue or on an image, blue on white), headline 48/54 Bold,
  optional subheadline Light, an approved image with a Uniper Blue gradient for legibility,
  and the tagline bottom-right with the beating-heart frame or signet if the asset is available.
- **Inside:** brochure title in the running header 9pt Bold; headline 48/54 or 34/42; body 9/12 Light;
  vertical Uniper Blue rule for highlighted quotes; page numbers at the outer margin;
  footnotes 7/10; captions 9/12.
- **Back cover:** contact block (company, address, email, www.uniper.energy) and publication date as **MM/YYYY**.
  Image credits go in the imprint.
- For everyday business documents (memos, internal reports), keep it simpler:
  Arial, white page, small logo top-left, Uniper Blue headings.

## 4. HTML (pages, dashboards, portals, artifacts)

Drop in these tokens and build on them:

```css
:root{
  --uniper-blue:#0476D9; --dark-blue-2:#00304F; --dark-blue-1:#005584;
  --light-blue-3:#68AFE1; --light-blue-2:#B0CFEE; --light-blue-1:#D3E4F6;
  --green:#007335; --orange:#EE7203; --purple:#5F2176; --brown:#572713;
  --white:#FFFFFF; --text:#00304F; --muted:#5A6B78;
  --font-brand:"DIN Next LT Pro","DIN Next",Arial,Helvetica,sans-serif;
  --font-system:Arial,Helvetica,sans-serif;
  --radius:12px; /* rounded corners echo the logo forms */
}
body{font-family:var(--font-brand);color:var(--text);background:var(--white);line-height:1.4}
h1{font-weight:700;line-height:1.1;color:var(--uniper-blue)}
h2,h3{font-weight:700;color:var(--uniper-blue)}
.lead{font-weight:300}
a{color:var(--uniper-blue)}
.btn{background:var(--uniper-blue);color:#fff;border-radius:999px;padding:.6em 1.2em;border:0}
.callout{border-radius:50%;color:#fff;text-align:center}
.highlight{background:var(--light-blue-2);padding:0 .15em} /* single headline words only */
```

- Only load DIN Next as a web font if a licensed web font is available. Otherwise fall back to Arial.
- **Header:** official logo image top-left on white (blue logo), or on a Uniper Blue bar (white logo).
  Respect its clear space. Give it `alt="Uniper"`.
- **Hero:** Uniper Blue, or an approved image with a blue gradient overlay. Headline and short lead text only.
- **Footer:** tagline "The beating heart of energy." on the side opposite the logo, www.uniper.energy,
  and the legal and contact links.
- Body text uses Dark Blue 2. Uniper Blue is for headings, links and primary actions.
  Accents appear only as small highlights, at most two per component.
- Charts: same order as PowerPoint (§2). Light blue tints for gridlines and areas.
- Dark mode is not defined by the manual. If you need it, use Dark Blue 2 as the background,
  white text, the white logo, and Light Blue 3 for links. Flag it as an interpretation.
- Check that the layout is responsive and that contrast meets the checks in §1.4.

---

## 5. Pre-delivery checklist
- [ ] Official logo file used, not modified, clear space kept, correct colour for the background
- [ ] Tagline wording matches logo presence, and it sits diagonally opposite the logo
- [ ] No subsidiary, team or project logo lock-ups; internal names use typographic marking
- [ ] Uniper Blue and white dominate; ≤ 2 accents per graphic element; no accent behind the logo
- [ ] Arial for Office output, DIN Next (or a declared fallback) for brand and web output; no all-caps
- [ ] Callouts are on-palette with white text, short, and one style only
- [ ] No "steadily greener" headline without brand approval
- [ ] Contrast checked, especially white on orange or light blue
- [ ] Placeholders (logo, heartbeat, imagery) are clearly flagged for the user to replace with media-library assets
