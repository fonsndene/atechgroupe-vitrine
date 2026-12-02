---
name: ATECH GROUPE
description: Clean white agency layout in ATECH blue, adopted from a reference design supplied by the owner. White-label production partner in Dakar for international agencies.
colors:
  blue: "#1E4FD6"
  blue-deep: "#15309B"
  blue-bright: "#3A6BF0"
  blue-soft: "#EEF2FE"
  blue-line: "#D6E0FB"
  ink: "#0F1730"
  text: "#4B5368"
  muted: "#7A8297"
  line: "#E8EBF3"
  white: "#FFFFFF"
  bg-soft: "#F6F8FD"
  star: "#F5B400"
  error: "#C02B2B"
typography:
  display:
    fontFamily: "'Poppins', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(34px, 4.6vw, 56px)"
    fontWeight: 600
    lineHeight: 1.16
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "'Poppins', system-ui, sans-serif"
    fontSize: "clamp(28px, 3.4vw, 40px)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title:
    fontFamily: "'Poppins', system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 600
    lineHeight: 1.3
  body:
    fontFamily: "'Poppins', system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.65
  small:
    fontFamily: "'Poppins', system-ui, sans-serif"
    fontSize: "13.5px"
    fontWeight: 400
    lineHeight: 1.55
  kicker:
    fontFamily: "'Poppins', system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.12em"
    textTransform: uppercase
  button:
    fontFamily: "'Poppins', system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    letterSpacing: "0.02em"
    textTransform: uppercase
rounded:
  button: "8px"
  card: "14px"
  panel: "18px"
  pill: "50%"
spacing:
  gutter: "clamp(16px, 4vw, 40px)"
  section: "clamp(64px, 8vw, 104px)"
  card-pad: "18px 20px"
  stack-gap: "14px"
  grid-gap: "18px"
  max-width: "1200px"
shadows:
  card: "0 10px 30px rgba(21,48,155,.08)"
  small: "0 4px 14px rgba(21,48,155,.07)"
  button: "0 8px 20px rgba(30,79,214,.25)"
components:
  button-primary: { background: "{colors.blue}", color: "#fff", radius: "{rounded.button}", height: "48px", hover: "{colors.blue-deep} + translateY(-2px)" }
  button-ghost: { background: "#fff", border: "1.5px {colors.blue}", color: "{colors.blue}" }
  circle-arrow: { size: "48px", border: "1.5px {colors.blue-line}", hover: "fill {colors.blue}, rotate -30deg" }
  chip: { background: "#fff", radius: "10px", shadow: "{shadows.card}", variants: ["dark (ink)", "soft (blue-soft)"] }
  service-card: { layout: "icon 64px | text | circle-arrow 40px", border: "1px {colors.line}", radius: "{rounded.card}" }
  project-card: { thumb: "4:3 inset 10px radius 10px", caption: "title + small category + arrow" }
  step-card: { number: "42px blue-soft disc", highlighted: "NDA step: blue border + filled disc" }
  testimonial: { stars: "{colors.star}", footer: "logo disc 44px + name + role" }
  banner: { background: "linear-gradient(120deg, blue-deep, blue 60%, blue-bright)", radius: "{rounded.panel}" }
  ticker: { background: "{colors.blue}", color: "#fff", speed: "34s linear loop" }
---

## Overview
The homepage follows a reference layout the owner supplied and asked to adopt: a clean white agency template with a cut-out portrait on an organic colour blob, floating white chips, a full-width skills ticker, rounded service and project cards, an about block with stats, a gradient call-to-action banner and a four-column footer. Its purple was translated to ATECH blue at the owner's request. Content stays ATECH's own: white-label production for international agencies, NDA before every brief, five-step process, FR default with an EN toggle.

## Colors
- **ATECH blue #1E4FD6** carries every action, highlighted headline words, the ticker, the blobs and the banner. Deep blue #15309B is the hover and gradient end; bright #3A6BF0 the gradient start.
- **Blue soft #EEF2FE** fills icon tiles, step discs and reassurance notes.
- **Ink #0F1730** for headings; **text #4B5368** for body; **muted #7A8297** for captions.
- Ground is white with one soft-blue band (#F6F8FD) for the about section.
- Star yellow #F5B400 only for review stars and the hero bolt decoration.

## Typography
Poppins throughout (400 to 700). Headlines are 600 weight with one or two words set in blue. Kickers are small uppercase blue labels flanked by dots, centred above section titles (left-aligned beside an image). Buttons use uppercase 14px semibold.

## Layout
Max width 1200px, fluid gutters. Two-column hero (text left, portrait right) collapsing to one column under 820px. Services: list left, tablet mockup right. Projects: 4 columns, 2 under 1024px, 1 under 560px; a fifth project appears via "Voir tous les projets". Process: 5 steps in a row, 2 then 1 on smaller screens.

## Elevation & Depth
Flat white cards with 1px hairlines; soft blue-tinted shadows appear on hover and on floating chips, the form card and the highlighted NDA step.

## Shapes
8px buttons, 14px cards, 18px panels, circles for arrow buttons, chips' dots, step numbers and logo discs. Organic blobs via asymmetric border-radius behind portraits.

## Components
See frontmatter. Primary button always pairs with a circle-arrow button. Service cards link to the brief form and prefill the production type.

## Do's and Don'ts
- Do keep blue as the only accent colour; do highlight at most two words per headline.
- Do label generated portraits as illustrative; replace them with real team photos when available.
- Don't reintroduce the removed online shop or invent agency clients, certifications or prices.
- Don't add purple from the reference.

### Known gaps
- Hero and about portraits are generated illustrative images (alt text says so), not real team members.
- The tablet mockup shows a generic dashboard illustration, not a specific ATECH deliverable.
