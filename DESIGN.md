---
name: ATECH GROUPE
description: Produced in Dakar, delivered under your brand. A production bill of lading for international agencies.
colors:
  paper: "#ECF0F6"
  paper-deep: "#E2E8F2"
  bar-white: "#F8F8F8"
  sheet-white: "#FFFFFF"
  ink: "#0E1F45"
  ink-soft: "#46536F"
  ink-hairline: "rgba(14,31,69,.35)"
  action-blue: "#0B3CA8"
  action-blue-deep: "#082E85"
  seal-orange: "#EF6A1D"
  error-rust: "#B3410B"
  harbor-mist: "#9FB0D3"
  harbor-fog: "#C4CDE0"
typography:
  display:
    fontFamily: "'Stick No Bills', 'Arial Narrow', sans-serif"
    fontSize: "clamp(44px, 12.6vw, 96px)"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "0"
  headline:
    fontFamily: "'Stick No Bills', 'Arial Narrow', sans-serif"
    fontSize: "clamp(46px, 6.2vw, 104px)"
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: "0.01em"
  title:
    fontFamily: "'Stick No Bills', 'Arial Narrow', sans-serif"
    fontSize: "clamp(28px, 2.2vw, 36px)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.01em"
  body:
    fontFamily: "'Spline Sans', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  lede:
    fontFamily: "'Spline Sans', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(17px, 1.35vw, 21px)"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "'Barlow Condensed', 'Arial Narrow', sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.08em"
  reference:
    fontFamily: "'Barlow Condensed', 'Arial Narrow', sans-serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.06em"
    fontFeature: "tnum"
rounded:
  none: "0"
  control: "6px"
  round: "50%"
spacing:
  gutter: "clamp(16px, 3.4vw, 64px)"
  band: "clamp(80px, 9vw, 150px)"
  grid-gap: "clamp(14px, 1.4vw, 22px)"
  cell: "22px 20px"
  panel: "clamp(26px, 3.2vw, 52px)"
  rule: "2px"
components:
  button-primary:
    backgroundColor: "{colors.action-blue}"
    textColor: "{colors.sheet-white}"
    rounded: "{rounded.control}"
    padding: "15px 26px"
    typography: "{typography.body}"
  button-primary-hover:
    backgroundColor: "{colors.action-blue-deep}"
    textColor: "{colors.sheet-white}"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "15px 26px"
  button-outline-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.sheet-white}"
  form-cell:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "12px 14px"
  manifest-row:
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "{spacing.cell}"
  slip:
    backgroundColor: "{colors.sheet-white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  stage-dot:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.round}"
    size: "56px"
  stage-dot-done:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.sheet-white}"
  stage-dot-sealed:
    backgroundColor: "{colors.seal-orange}"
    textColor: "{colors.ink}"
  footer:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.harbor-fog}"
---

# Design System: ATECH GROUPE

## Overview

**Creative North Star: "The Production Bill of Lading"**

Every project is tracked cargo: briefed, sealed under NDA, produced in Dakar, delivered under the agency's brand. The whole site is written on one document, ATECH's own production bill of lading, laid on cool white paper and ruled in navy ink. Headlines are container stencil, field labels are condensed caps, references are numbered (ATG-01, ATG-R01, ATG-2026), and the physical marks of shipping (a rubber stamp, a string-tied orange seal tag, daylight port photography) carry the trust the agency needs before it sends a brief.

The world is daylight and paper, not a showreel. It refuses the dark agency hero and the generic white SaaS hero. Density is that of a filled-in form: every section sits inside a 2px navy frame, divided into ruled cells, with generous band spacing between documents. Colour is almost entirely paper and ink; blue does the acting, and orange is the single seal.

The system is bilingual by construction: French is the default text, English lives in `data-en` (and `data-en-alt`, `data-en-aria-label`) on the same element, and every layout must hold both lengths.

**Key Characteristics:**
- Cool paper ground, navy ink rules, stencil caps for every heading.
- Ruled cells and 2px frames instead of cards, shadows or tinted panels.
- Numbered references (ATG-0x) as the indexing device for services, projects and orders.
- Physical plates (paper grain, rubber stamp, NDA seal tag, ink wear) as the only texture.
- One blue for action, one orange for the seal.

## Colors

A two-ink document: navy on cool paper, with brand blue for action and a single safety orange for the NDA seal.

### Primary
- **Dakar Action Blue** (`action-blue`): every primary action (Envoyer un brief, nav CTA), form focus outline, input accent, the "OK" visa stamp on testimonials, and the A monogram (`assets/atech-a-blue.svg`). Hover deepens to **Night Hold Blue** (`action-blue-deep`).

### Secondary
- **Seal Orange** (`seal-orange`): the NDA seal tag plate and the sealed stage of the project tracker, nothing else by intent.

### Neutral
- **Bill Paper** (`paper`): page background, menu sheet, stage dots at rest, the white-label flow boxes. Tiled with the `paper.png` grain plate on the hero and on panelled sections.
- **Manifest Grey** (`paper-deep`): table header row and the footnote row of the service manifest.
- **Quay White** (`sheet-white`): raised sheets inside the document (project slips, the brief form, the sealed clause, avatar discs).
- **Bar White** (`bar-white`): the fixed navigation bar only.
- **Navy Ink** (`ink`): all text, every rule and frame, completed stage dots, the outlined-button hover fill, the footer ground, the "us" step of the white-label flow.
- **Faded Ink** (`ink-soft`): ledes, body copy inside cells, field labels.
- **Ink Hairline** (`ink-hairline`): the 1px inner dividers between rows and cells, under the 2px outer frame.
- **Harbor Mist** (`harbor-mist`) and **Harbor Fog** (`harbor-fog`): footer headings/legal line and footer body text on Navy Ink.
- **Rust** (`error-rust`): the form error message text only.

### Named Rules
**The One Seal Rule.** Seal Orange marks the NDA seal and the current (sealed) tracking state. It is never a button, link, heading, highlight or decoration. If orange appears anywhere a seal is not being applied, it is wrong.

**The Blue Acts Rule.** Dakar Action Blue is for things a visitor can do. Information, headings and rules are Navy Ink.

**The Two-Ink Rule.** Surfaces are paper tones and white; there are no tinted feature panels, gradients of hue, or dark sections other than the Navy Ink footer.

## Typography

**Display Font:** Stick No Bills (with Arial Narrow, sans-serif)
**Body Font:** Spline Sans (with system-ui, -apple-system, Segoe UI, sans-serif)
**Label Font:** Barlow Condensed (with Arial Narrow, sans-serif)
**Masthead Font:** Jockey One, used only for the ATECH GROUPE name in the bill-of-lading header row.

**Character:** Container stencil for anything that names a thing, condensed caps for anything that labels a field, and a plain humanist sans for anything that must be read in full. The pairing reads as a filled-in shipping document.

### Hierarchy
- **Display** (800, two lines, uppercase, line-height 1.02): the hero headline only. On desktop it is sized to the hero container (5.06cqw) and stretched vertically (`scaleY(1.16)`) to read as painted stencil, with the `ink-wear.png` plate laid over it.
- **Headline** (700, uppercase, line-height 0.95): every section title (`h2`).
- **Title** (700, uppercase, line-height 1): service names in the manifest, clause, stage and slip titles (`h3`), ranging roughly 24–46px by context.
- **Body** (400, 17px, line-height 1.6; 16px under 640px): paragraphs, testimonials, FAQ answers (max 72ch). Ledes sit at 17–21px in Faded Ink, max 58ch.
- **Label** (600, 14px, 0.08em, uppercase): field names in ruled cells, table headers, contact keys, form labels (13px, 0.1em).
- **Reference** (700, 20px, 0.06em, tabular numerals): ATG-0x numbers and order numbers.

### Named Rules
**The Stencil Names Rule.** Headings that name a service, stage, project or section are stencil uppercase. Running text is never stencil and never uppercase.

**The Field Label Rule.** Condensed caps label a value that sits beside or below them inside a ruled cell (key / value). They are not decorative tags floated above headings.

## Layout

A single column of documents on paper. Content is held in a centred wrap (max 1600px) with a fluid side gutter (`spacing.gutter`); each section is a band with `spacing.band` of vertical padding, and consecutive bands drop their top padding so documents stack at an even rhythm.

Section heads are a two-column grid (headline left at ~1.05fr, lede right at ~0.95fr, bottom-aligned). Inside documents, structure comes from grids of ruled cells: a 5-column field row in the hero, a 4-column manifest table, 3 clause columns, 5 tracker stages, a 6-track slip grid (two wide slips, three narrow), 3 testimonial visas, a 4/7 FAQ split and a 5/7 brief split.

The desktop hero is a comp-locked plate: a 2688:1520 container with every element absolutely positioned in percentages and sized in container units (left ~60% the bill of lading, right ~40% full-height port photo). It is a one-off composition, not a layout pattern to reuse.

Breakpoints: at 1100px the navigation collapses to a burger with a full-screen paper menu, the hero becomes a stacked sheet followed by the photo, and every multi-column grid becomes a single column (the tracker turns vertical). At 640px the manifest table becomes stacked rows and the form grid one column.

## Elevation & Depth

There are no shadows anywhere in the system. Depth is the depth of paper: a 2px Navy Ink frame defines a document, white sheets sit on Bill Paper, the paper-grain plate gives the ground its tooth, and physical plates (the NDA tag hanging over the sheet edge, the stamp, the seal tag clipped to the sealed clause) are the only objects that sit "on top".

### Named Rules
**The Flat Paper Rule.** No `box-shadow`, no blur, no glass. If something must stand forward, it gets a white sheet and a 2px ink frame, or it is a photographed plate.

## Shapes

Square-cornered throughout: frames, cells, tables, slips, clauses, form fields and the white-label flow boxes have no radius. Two exceptions are deliberate: controls (buttons, burger, menu close) carry a slight 6px corner, and circles are reserved for tracker stage dots and client logo discs. Frames are 2px Navy Ink; inner dividers are 1px Ink Hairline. Testimonial visas use a 2px dashed frame. The tracker line is 3px.

## Components

### Buttons
Plain, firm and printed.
- **Shape:** slightly softened corners (6px), 2px border, 15px × 26px padding, Spline Sans 600 at 16px.
- **Primary:** Dakar Action Blue fill and border, white text; hover to Night Hold Blue.
- **Outline:** transparent with a Navy Ink border and text; hover fills with Navy Ink and turns text white.
- **Active:** presses down 1px. Transitions 0.2s on the house ease.

### Ruled cells (form and field rows)
- **Style:** square cells divided by 1px ink; label in Label style above the value; input borders removed so the cell is the field.
- **Focus:** the whole cell takes a faint blue wash (`rgba(11,60,168,.07)`) and a 2px Action Blue inset outline.
- **Error:** the cell takes an orange wash and outline (see drift note in Do's and Don'ts); the message below is Rust.

### Service manifest
A full-width table framed in 2px ink: reference column (ATG-0x), stencil service name, Faded Ink description, condensed deliverable format. Header row on Manifest Grey; rows hover with a faint blue wash. Under 640px each row stacks.

### Project slips
White sheets with a 2px ink frame: photo on top (16:9 for the wide pair, 4:3 for the rest) over a ruled head line carrying the ATG-R0x reference and sector, then stencil title and short copy. The photo eases to 1.035 scale on hover.

### Visas (testimonials)
Half-transparent white sheets in a 2px dashed frame, quote in body type, client logo in a 48px ink-ringed disc, and an "OK" stamp in Action Blue rotated −6° in the corner.

### Navigation
A fixed full-width Bar White strip with a 1px light border: monogram, rule, wordmark; centred text links in Navy Ink (hover Action Blue); FR | EN toggle (pressed language in bold); blue primary CTA. Under 1100px: burger and a full-screen paper menu with stencil links ruled in 2px ink.

### Project tracker (signature)
Five numbered stages on a 3px faded line inside a paper-grained frame. When it scrolls into view, stages fill to Navy Ink one by one (480ms apart) while the line draws across; the NDA stage turns Seal Orange. Vertical under 1100px. With reduced motion, the final state appears at once.

### Plates
Raster plates in `assets/plates/` are part of the system: `paper.png` (ground grain), `ink-wear.png` (headline wear), `stamp.webp`, `nda-tag.webp` (the seal), `photo.webp` (daylight port). On load the hero tag swings once and settles, and the stamp presses in once; both are skipped under reduced motion.

## Do's and Don'ts

### Do:
- **Do** build every new section as a document: 2px Navy Ink frame, ruled cells, stencil title, condensed field labels.
- **Do** index things with ATG references (ATG-0x services, ATG-R0x projects) in the Reference style with tabular numerals.
- **Do** keep body text in Spline Sans at line-height 1.5–1.6, sentence case.
- **Do** write every string in French with its English in `data-en` on the same element, and check both lengths.
- **Do** honour `prefers-reduced-motion`: reveals, the tag swing, the stamp and the tracker all resolve to their final state.

### Don't:
- **Don't** use Seal Orange for anything but the NDA seal and the sealed tracking state.
- **Don't** add shadows, glass, gradients of hue or dark showreel sections; depth is paper, frames and plates.
- **Don't** round frames, cells or sheets; radius belongs only to controls (6px) and to dots and logo discs.
- **Don't** set running text in stencil or uppercase.
- **Don't** imitate a real port authority or official document branding; the bill of lading is ATECH's own.
- **Don't** reuse the hero's container-unit absolute positioning as a layout pattern.

### Known gaps (shipped, not rules)
- The hero paper plate reads flatter than the approved comp's crumpled sheet.
- The hero headline ink wear is subtle.
- The build still uses Seal Orange for the global focus ring and the invalid form cell; this contradicts the One Seal Rule and is recorded as drift, not system.
- The desktop hero lede is set at line-height 1.24, tighter than the body rule; it is a comp-matching exception, not a value to reuse.
