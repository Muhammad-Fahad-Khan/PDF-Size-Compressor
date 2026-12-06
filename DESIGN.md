---
name: PDF Size Compressor
description: Compress a PDF to an exact KB or MB size, in the browser, one card and one path.
colors:
  ground-grey: "#f3f4f6"
  card-white: "#ffffff"
  sunken-grey: "#f9fafb"
  ink: "#111827"
  ink-secondary: "#4b5563"
  hairline: "#e5e7eb"
  hairline-strong: "#cbd5e1"
  action-blue: "#2563eb"
  action-blue-deep: "#1d4ed8"
  blue-wash: "#eff6ff"
  blue-edge: "#bfdbfe"
  info-ink: "#1e3a8a"
  fits-green: "#15803d"
  fits-wash: "#f0fdf4"
  fits-edge: "#bbf7d0"
  shortfall-amber: "#b45309"
  shortfall-wash: "#fffbeb"
  shortfall-edge: "#fde68a"
  shortfall-ink: "#78350f"
  error-red: "#b91c1c"
  error-wash: "#fef2f2"
  error-edge: "#fecaca"
  error-ink: "#7f1d1d"
typography:
  display:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.75rem, 4.2vw, 2.5rem)"
    fontWeight: 750
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    letterSpacing: "-0.015em"
  title:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "19px"
    fontWeight: 700
  title-small:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "17px"
    fontWeight: 700
  figure:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "28px"
    fontWeight: 750
    lineHeight: 1.2
    letterSpacing: "-0.02em"
    fontFeature: "tnum"
  body:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.55
  body-small:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 400
  caption:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
  label:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    letterSpacing: "0.04em"
  mono:
    fontFamily: "ui-monospace, SFMono-Regular, Consolas, monospace"
    fontSize: "13px"
    lineHeight: 1.6
rounded:
  segment: "6px"
  mark: "8px"
  control: "10px"
  panel: "12px"
  card: "16px"
  pill: "999px"
spacing:
  hairline-gap: "4px"
  tight: "8px"
  snug: "12px"
  base: "16px"
  roomy: "24px"
  card: "28px"
  section: "56px"
components:
  button-primary:
    backgroundColor: "{colors.action-blue}"
    textColor: "{colors.card-white}"
    rounded: "{rounded.control}"
    padding: "10px 16px"
  button-primary-hover:
    backgroundColor: "{colors.action-blue-deep}"
  button-primary-large:
    backgroundColor: "{colors.action-blue}"
    textColor: "{colors.card-white}"
    rounded: "{rounded.control}"
    padding: "14px 20px"
    width: "100%"
  button-secondary:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "10px 16px"
  button-secondary-hover:
    backgroundColor: "{colors.sunken-grey}"
  card:
    backgroundColor: "{colors.card-white}"
    rounded: "{rounded.card}"
    padding: "28px"
  drop-zone:
    backgroundColor: "{colors.sunken-grey}"
    rounded: "{rounded.panel}"
    padding: "44px 24px"
  drop-zone-hover:
    backgroundColor: "{colors.blue-wash}"
  chip:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "8px 16px"
  chip-selected:
    backgroundColor: "{colors.blue-wash}"
    textColor: "{colors.action-blue-deep}"
  size-input:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "10px 12px"
  segmented-track:
    backgroundColor: "{colors.ground-grey}"
    padding: "4px"
  segmented-option:
    textColor: "{colors.ink-secondary}"
    rounded: "{rounded.segment}"
    padding: "4px 12px"
  segmented-option-selected:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.ink}"
  option-card:
    backgroundColor: "{colors.card-white}"
    rounded: "{rounded.panel}"
    padding: "14px 16px"
  option-card-selected:
    backgroundColor: "{colors.blue-wash}"
  switch:
    backgroundColor: "{colors.hairline-strong}"
    rounded: "{rounded.pill}"
    width: "40px"
    height: "24px"
  switch-on:
    backgroundColor: "{colors.action-blue}"
  message-info:
    backgroundColor: "{colors.blue-wash}"
    textColor: "{colors.info-ink}"
    rounded: "{rounded.control}"
    padding: "12px 14px"
  message-warn:
    backgroundColor: "{colors.shortfall-wash}"
    textColor: "{colors.shortfall-ink}"
    rounded: "{rounded.control}"
    padding: "12px 14px"
  message-error:
    backgroundColor: "{colors.error-wash}"
    textColor: "{colors.error-ink}"
    rounded: "{rounded.control}"
    padding: "12px 14px"
  result-fits:
    backgroundColor: "{colors.fits-wash}"
    rounded: "{rounded.panel}"
    padding: "20px"
  result-shortfall:
    backgroundColor: "{colors.shortfall-wash}"
    rounded: "{rounded.panel}"
    padding: "20px"
  tag:
    backgroundColor: "{colors.action-blue}"
    textColor: "{colors.card-white}"
    rounded: "{rounded.pill}"
    padding: "2px 8px"
---

# Design System: PDF Size Compressor

## Overview

**Creative North Star: "The One Clear Path"**

This is the category standard played straight, at the craft level of iLovePDF, Smallpdf and Squoosh. A cool grey ground holds one centered white card, and that card holds the whole job: choose a PDF, choose a size, compress, download. Nothing competes with it. There are no stat tiles, no dashboards, no decorative imagery. The only color that asks for attention is one blue, and it means "act here" or "this is selected".

Density is calm and generous: a 720px column, 28px card padding, 16px body type, controls large enough for non-technical visitors. Hierarchy comes from weight and size inside a single system sans, not from contrast between typefaces. Every file size is set in tabular figures so before and after numbers line up and read as data.

Status has its own small vocabulary. Green says the file fits. Amber says it could not reach the target. Red is kept for errors. Each status arrives as a soft wash with a matching edge and a deep ink, never as a saturated fill.

**Key Characteristics:**
- One centered card on a cool grey ground; one primary action per state.
- One blue for action and selection; green, amber and red only for status.
- System UI sans throughout, heavy weights (700-750) for headings, tabular figures for sizes.
- Soft two-layer shadows and 1px hairlines; rounded corners stepping 6 / 10 / 12 / 16px.
- 2px-stroke line icons drawn inline in SVG.

## Colors

A neutral grey-and-white field with a single action blue, plus three status families that each come as wash, edge and ink.

### Primary
- **Action Blue** (`action-blue`): the primary button, the brand mark, selected chips' and option cards' borders, the switch when on, the progress fill, the step numbers, the "Recommended" tag. Hovers deepen to **Action Blue Deep** (`action-blue-deep`), which is also the link color and selected-chip text.
- **Blue Wash / Blue Edge** (`blue-wash`, `blue-edge`): the selected state's fill (chips, option cards, drop zone on hover or drag) and the info message border. Blue Edge is also the text selection color.

### Tertiary (status)
- **Fits Green** (`fits-green`, `fits-wash`, `fits-edge`): only the successful result panel and its check icon.
- **Shortfall Amber** (`shortfall-amber`, `shortfall-wash`, `shortfall-edge`, `shortfall-ink`): the "could not reach the target" result and warning messages.
- **Error Red** (`error-red`, `error-wash`, `error-edge`, `error-ink`): error messages and the PDF file badge.
- **Info Ink** (`info-ink`): text inside info messages on Blue Wash.

### Neutral
- **Ground Grey** (`ground-grey`): the page background and the segmented-control track.
- **Card White** (`card-white`): cards, header, footer, secondary buttons, chips, inputs.
- **Sunken Grey** (`sunken-grey`): recessed surfaces inside the card (drop zone, file row) and the hover fill for white controls.
- **Ink** (`ink`): all primary text. **Ink Secondary** (`ink-secondary`): sub lines, hints, descriptions, meta.
- **Hairline** (`hairline`): card borders, header and footer rules, the progress track, the compare pane frame. **Hairline Strong** (`hairline-strong`): borders on interactive controls (chips, inputs, option cards, dashed drop edge, FAQ rules) and the switch when off.

### Named Rules
**The One Blue Rule.** Blue means "act here" or "this is selected". It is never used for decoration, and no second accent is introduced.

**The Status Triad Rule.** Status colors always ship as a triad: wash background, edge border, deep ink text. Green is reserved for "fits", amber for "could not reach", red for errors.

## Typography

**Display Font:** system-ui (with -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif)
**Body Font:** the same system stack
**Label/Mono Font:** ui-monospace, SFMono-Regular, Consolas (the optional technical log only)

**Character:** One native sans, made to feel deliberate by heavy display weights, tight negative tracking at large sizes, and tabular numerals wherever a size is shown.

### Hierarchy
- **Display** (750, clamp(1.75rem, 4.2vw, 2.5rem), 1.15, -0.025em): the single centered H1.
- **Headline** (700, 22px, -0.015em): section headings below the card (How it works, FAQ).
- **Title** (700, 19px): the drop title, the result verdict, the compare heading.
- **Title Small** (700, 17px): field legends inside the card; the brand name at 17px.
- **Figure** (750, 28px, 1.2, -0.02em, tabular): before and after sizes in the result.
- **Body** (400, 16px, 1.55): default text; the intro sub line runs at 18px, max 44ch; FAQ answers max 65ch.
- **Body Small / Caption** (15px / 14px): hints, descriptions, meta, privacy line, footer.
- **Label** (600, 13px, 0.04em, uppercase): only the "Before" / "After" labels above size figures.

### Named Rules
**The Tabular Sizes Rule.** Every byte count, preset chip and size input uses `font-variant-numeric: tabular-nums`.

**The One Family Rule.** Hierarchy comes from weight and size in the system sans. No display face is added.

## Layout

A single centered column. The tool lives in a 720px wrap; the header, footer and below-card sections align to a 1040px container with 20px side padding. Main padding is 48px top and 64px bottom. The intro is centered with 28px below it; sections below the card start 56px down. Inside the card, fields are separated by 28px, groups by 14-16px, inline controls by 8-12px.

How-it-works is a three-column grid (24px gap) that collapses to one column at 640px; the before/after compare grid does the same. At 560px the card padding drops to 16px and main padding to 32px / 12px / 48px.

## Elevation & Depth

Soft and low. Depth comes from white surfaces on a grey ground, a 1px hairline, and one ambient two-layer shadow on the card. Inside the card, surfaces recess (Sunken Grey) rather than lift.

### Shadow Vocabulary
- **Card** (`box-shadow: 0 1px 2px rgba(17, 24, 39, 0.05), 0 12px 32px -16px rgba(17, 24, 39, 0.18)`): the main card only.
- **Primary button** (`box-shadow: 0 1px 2px rgba(37, 99, 235, 0.3), 0 6px 16px -8px rgba(37, 99, 235, 0.6)`): a faint blue glow under the primary action.
- **Small lift** (`box-shadow: 0 1px 2px rgba(17, 24, 39, 0.12)`): the selected segment and the switch knob (at 0.2 black); the drop icon tile at 0.06.
- **Focus ring** (`outline: 3px solid rgba(37, 99, 235, 0.45); outline-offset: 2px`); inputs use `0 0 0 3px rgba(37, 99, 235, 0.2)` on focus-within.

### Named Rules
**The Soft Lift Rule.** Shadows are diffuse with negative spread and low alpha. No hard offset shadows.

## Shapes

Gently rounded throughout, with the radius growing with the size of the surface: segments 6px, the brand mark 8px, buttons, inputs, messages and pager 10px, inner panels (drop zone, file row, option cards, result) 12px, the drop icon tile 14px, the main card 16px. Chips, tags, the switch, the progress bar and the size pill are full pills (999px); step numbers are circles. Borders are 1px; the drop zone alone uses a 2px dashed edge. Icons are 2px-stroke line drawings.

## Components

### Buttons
- **Shape:** gently rounded (10px), 600 weight, 8px icon gap.
- **Primary:** Action Blue fill, white text, 10px 16px, with the blue glow shadow. The large variant is full width at 14px 20px, 17px text; in the drop zone it is 12px 28px.
- **Hover / Focus:** fill deepens to Action Blue Deep over 0.15s; global 3px blue focus ring. Disabled at 0.55 opacity.
- **Secondary:** white with a Hairline Strong border; hover fills Sunken Grey.
- **Link button:** Action Blue Deep, underlined, 3px offset, no box.

### Chips (size presets)
- **Style:** white pill, Hairline Strong border, 600 weight, 15px, 8px 16px, tabular figures.
- **State:** hover turns the border blue; selected (`aria-pressed`) uses Blue Wash fill, blue border, Action Blue Deep text. Disabled at 0.4 opacity.

### Cards / Containers
- **Corner Style:** 16px.
- **Background:** Card White on Ground Grey.
- **Shadow Strategy:** the Card shadow (see Elevation).
- **Border:** 1px Hairline.
- **Internal Padding:** 28px, 16px under 560px.

### Inputs / Fields
- **Size input:** white, 1px Hairline Strong, 10px radius, 18px bold tabular number at 10px 12px, joined to a KB/MB segmented control.
- **Focus:** border turns blue with a 3px 20% blue halo.

### Segmented Control
A Ground Grey track with 4px padding and a left hairline; options are 14px bold Ink Secondary text at 4px 12px, 6px radius. The selected option becomes a white tile with Ink text and the small lift shadow. In the compare toolbar the track carries its own Hairline Strong border and 10px radius.

### Option Cards
Radio choices as 12px-rounded panels, 14px 16px, Hairline Strong border, an 18px native radio tinted blue. Hover turns the border blue; checked adds Blue Wash. Title at 650 weight, description in Ink Secondary 15px. A solid blue pill **Tag** (12px, 700) marks the recommended option.

### Switches
A 40 x 24px pill track in Hairline Strong with an 18px white knob; on, the track turns Action Blue and the knob slides 16px over 0.2s on the house ease. Sits right of a label with small Ink Secondary helper text.

### Messages
Inline notices: 10px radius, 12px 14px, 15px text, icon left. Info, warn and error each use their wash, edge and ink (Status Triad Rule). Links inside inherit the message ink at 600 weight.

### Drop Zone
2px dashed Hairline Strong on Sunken Grey, 12px radius, 44px 24px, centered: a 56px white icon tile with a blue line icon, a 19px bold title, an "or" line, and the primary button. Hover or drag turns the edge blue and the fill Blue Wash; the card gets a 3px blue outline while dragging.

### Result
A 12px-rounded panel, 20px padding, that rises in (10px, 0.5s). Fits uses the green triad, shortfall the amber triad; the verdict icon takes the status color. Before and after appear as Label over Figure with an arrow between and a white size pill pushed right. Download is the full-width primary button.

### Progress
An 8px Hairline pill track with a blue fill that eases its width over 0.35s.

### Navigation
A slim 64px white header with a bottom hairline: brand mark (32px blue rounded square with a white line icon) and 17px bold name left, a bordered 10px-radius GitHub link right, which fills Sunken Grey on hover.

## Do's and Don'ts

### Do:
- **Do** keep one centered card and one primary action per state.
- **Do** use Action Blue (#2563eb) only for action and selection, deepening to #1d4ed8 on hover.
- **Do** set every size in tabular figures.
- **Do** express status as wash + edge + ink, with green for fits, amber for shortfall, red for errors.
- **Do** step radii with surface size: 6 / 10 / 12 / 16px, pills at 999px.
- **Do** animate with `cubic-bezier(0.16, 1, 0.3, 1)` at 0.15-0.5s, and drop all motion under `prefers-reduced-motion`.
- **Do** draw icons as inline 2px-stroke SVG.

### Don't:
- **Don't** add stat tiles, dashboards or a telemetry panel around the tool.
- **Don't** introduce a second accent color or use green or amber decoratively.
- **Don't** use hard offset shadows or saturated status fills.
- **Don't** add a display typeface; the system sans carries every level.
