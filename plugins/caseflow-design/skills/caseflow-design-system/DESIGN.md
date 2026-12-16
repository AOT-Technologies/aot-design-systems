---
version: alpha
name: caseflow
description: caseflow's extensions to and deliberate overrides of the formsflow.ai design system. Load formsflow.ai's DESIGN.md first.
colors:
  primary: "#1529C4" # = formsflow indigo-shade; overrides formsflow primary (indigo-900)
  primary-hover: "#0E00AB" # overrides formsflow primary-hover; also links
  primary-weak: "#F4F5FF" # = formsflow indigo-50; selected and hover fills; info background
  text: "#1B1F3A" # tinted grey; overrides gray-900
  text-muted: "#565C7A" # tinted grey
  text-faint: "#5E6482" # tinted grey; tertiary text
  page: "#EEF0F9" # tinted grey page behind cards
  surface-2: "#E4E8F5" # tinted grey secondary surface
  border: "#D9DCEE" # tinted grey
  border-strong: "#737BA3" # tinted grey; control borders
  ink: "#181C45" # navigation rail
  rail-text: "#A9AEDC"
  rail-active: "#262B66" # rail hover and active fill
  success: "#0B6B58" # text
  success-bg: "#EAF8F2" # = formsflow green-100
  success-fill: "#248E62" # = formsflow green-shade; dots, bars, borders
  warning: "#7A5A0A" # text
  warning-bg: "#FDF7EA" # = formsflow yellow-100
  warning-fill: "#B88B24" # = formsflow yellow-shade; white cards only: 2.73:1 on the page
  critical: "#AF1746" # = formsflow pink-shade; text
  critical-bg: "#FCE8EE" # = formsflow pink-100
  critical-fill: "#E01E5A" # = formsflow pink-900; dots, bars, borders
  done: "#56657A" # lifecycle: closed
  done-bg: "#E7EBF0"
  done-text: "#33404F"
  intake-bg: "#E1E4F2" # lifecycle: intake tint
  chart-1: "#2F8AB7" # = formsflow blue-900
  chart-2: "#A94E00"
  chart-3: "#7F26BF" # = formsflow purple-shade
  chart-4: "#EA6B8E"
  chart-5: "#5467FC" # = formsflow indigo-700
  chart-6: "#176020"
  chart-7: "#BA64F8" # = formsflow purple-700
  chart-8: "#33548C"
  chart-seq-1: "#D37910" # ageing scale, in order
  chart-seq-2: "#B66605"
  chart-seq-3: "#995503"
  chart-seq-4: "#7E4502"
  chart-seq-5: "#633501"
  chart-other: "#7B8087"
  dark-primary: "#8D9AFD" # = formsflow indigo-500; overrides formsflow primary (indigo-900)
  dark-primary-hover: "#A4B0FF" # overrides formsflow primary-hover; also links
  dark-primary-weak: "#22306A" # selected and hover fills; info background
  dark-text: "#ECEEFB" # tinted grey; overrides gray-900
  dark-text-muted: "#BCC1E0" # tinted grey
  dark-text-faint: "#A8AED2" # tinted grey; tertiary text
  dark-page: "#080A18" # tinted grey page behind cards
  dark-surface: "#1A1E3B" # cards and dialogs (white in light mode)
  dark-surface-2: "#262B50" # tinted grey secondary surface
  dark-border: "#3A4170" # tinted grey
  dark-border-strong: "#8C93C4" # tinted grey; control borders
  dark-success: "#96DABE" # = formsflow green-500; text
  dark-success-bg: "#1E3F4A"
  dark-success-fill: "#2EB67D" # = formsflow green-900; dots, bars, borders
  dark-warning: "#F6D896" # = formsflow yellow-500; text
  dark-warning-bg: "#483F38"
  dark-warning-fill: "#ECB22E" # = formsflow yellow-900; dots, bars, borders
  dark-critical: "#F08EAC" # = formsflow pink-500; text
  dark-critical-bg: "#461E42"
  dark-critical-fill: "#E01E5A" # = formsflow pink-900; dots, bars, borders
  dark-done: "#7D8597" # lifecycle: closed
  dark-done-bg: "#222A35"
  dark-done-text: "#D3DBE6"
  dark-chart-1: "#2F8AB7" # = formsflow blue-900
  dark-chart-2: "#B04C26"
  dark-chart-3: "#BA64F8" # = formsflow purple-700
  dark-chart-4: "#9E9F1E"
  dark-chart-5: "#8D559A"
  dark-chart-6: "#5467FC" # = formsflow indigo-700
  dark-chart-7: "#0A7E3A"
  dark-chart-8: "#FA24A8"
  dark-chart-seq-1: "#FFE2CB" # ageing scale, in order
  dark-chart-seq-2: "#FFC392"
  dark-chart-seq-3: "#FEA24C"
  dark-chart-seq-4: "#E78B2F"
  dark-chart-seq-5: "#CF7506"
  dark-chart-other: "#A3A8B2"
  dark-on-primary: "#0C1033" # text on a dark-mode primary fill and on dark stamps
  dark-ink: "#0A0C24" # navigation rail
  dark-rail-text: "#9A9FD2"
  dark-rail-active: "#1C2160" # rail hover and active fill
  dark-intake-bg: "#2A2F5C" # lifecycle: intake tint
typography:
  mono:
    fontFamily: "'JetBrains Mono'"
    fontSize: 14px     # = formsflow body-sml size, caseflow's body text
    fontWeight: 400
    lineHeight: 20px
rounded:
  card: 3px      # = formsflow sm; cards and paper (formsflow cards use md)
  control: 5px   # = formsflow md; inputs, selects and buttons (formsflow buttons use pill)
  dialog: 8px    # no formsflow step between md and pill
shadows:
  card: "0 1px 2px rgba(24, 28, 69, 0.08), 0 2px 6px rgba(24, 28, 69, 0.07)"
  float: "0 4px 8px -2px rgba(24, 28, 69, 0.12), 0 12px 24px -6px rgba(24, 28, 69, 0.18)"
  panel: "-6px 0 16px -8px rgba(24, 28, 69, 0.18)"
  dark-card: "0 0 0 1px rgba(255, 255, 255, 0.04), 0 1px 2px rgba(0, 0, 0, 0.5), 0 4px 12px rgba(0, 0, 0, 0.4)"
  dark-float: "0 0 0 1px rgba(255, 255, 255, 0.06), 0 12px 28px -6px rgba(0, 0, 0, 0.6)"
  dark-panel: "-6px 0 16px -8px rgba(0, 0, 0, 0.6)"
---

# caseflow

## Overview

caseflow is a case management product built on formsflow.ai. This file holds
only what caseflow adds to formsflow or deliberately does differently.

- **Load formsflow.ai's DESIGN.md first, then this file.** Where the two
  differ, this file wins for caseflow. Everything this file doesn't mention
  (the colour ramps, type scale, spacing, voice, naming) comes from
  formsflow unchanged.
- Never copy formsflow values into caseflow work by hand. Use formsflow's
  token names; a comment `= formsflow <name>` in the front matter marks a
  caseflow role that is a formsflow primitive.
- This file covers caseflow's default theme. Tenant themes change the brand
  colour and fonts through caseflow's theme editor, not here.

## Colors

**Primary.** caseflow's primary is formsflow's darker indigo, not
formsflow's `primary`. Hover and links use `primary-hover`. Selected rows,
hover fills and info backgrounds use `primary-weak`. Info text uses
`primary`.

**Tinted greys.** Text, borders, the page and secondary surfaces are
blue-tinted greys, not formsflow's neutral grays. Use them for all neutral
UI. Cards and dialogs stay white on the `page` colour.

**Ink.** The navigation rail is `ink`, with `rail-text` and `rail-active`.

**Status.** Each status has three roles: the plain role for text and icons,
`-bg` for the tint behind it, and `-fill` for dots, bars and borders only.
Critical is formsflow pink and warning is formsflow yellow.

- Never use a status colour as the only sign of a status. Pair it with an
  icon or a label.
- Put `warning-fill` only on white cards: it is under 3:1 on `page`.
- Don't use formsflow `red` or `orange` for statuses.

**Lifecycle.** A case's stage tones point at other roles: intake at `ink`
(`intake-bg` behind it), active at `primary`, waiting at `warning`, execution
at `success`, exception at `critical`. Closed cases use `done`, `done-bg` and
`done-text`. In dark mode, intake points at `dark-text-faint`.

**Stamps** (late, soon, on track) are filled with the matching status text
colour (`critical`, `warning`, `success`): white text in light mode,
`dark-on-primary` in dark mode.

**Charts.** Assign `chart-1` to `chart-8` in order, never cycled. A ninth
series folds into "Other" (`chart-other`). Series colours may use status
hues, at steps unlike the status colours. Charts of outcomes use the status
fills. The ageing scale uses `chart-seq-1` to `chart-seq-5`, in order. A
series may change hue between light and dark mode: the dark palette is its
own set, not a flip of the light one.

**Dark mode.** formsflow has none. Every `dark-` role replaces the role of
the same name in dark mode. Dark text
colours come from formsflow's 500 steps and dark fills from its 900 steps.
Workflow diagrams stay light in both modes: shapes are drawn black on white.

## Typography

Use formsflow's type scale and Figtree. caseflow's body text is formsflow's
`body-sml`. caseflow adds one face, `mono`, for case numbers, keys and code.
In smaller text, keep JetBrains Mono at the size of the text around it.

## Elevation & Depth

caseflow keeps its own shadows, tinted with `ink`. Cards use `card`, floating
layers use `float`, side panels use `panel`. Use the `dark-` shadows
in dark mode.

## Shapes

- Buttons use `control`, not formsflow's `pill`. This is a deliberate
  caseflow decision.
- Inputs and selects use `control`. Cards and paper use `card`. Dialogs use
  `dialog`.

## Components

- **button-primary**: a solid `primary` fill with white text, `control`
  radius. On hover, `primary-hover`. This replaces formsflow's outlined pill
  button and is a deliberate caseflow decision. Use it for the one main
  action on a screen.
- **status pill**: status text on its `-bg` tint, with an icon or label.

## Do's and Don'ts

- Do load formsflow.ai's DESIGN.md before this file.
- Do use caseflow's tinted greys for neutral UI, not formsflow's gray ramp.
- Don't use `warning-fill` on the grey page.
- Don't use a status colour alone to show a status.
- Don't use formsflow's pill radius or outlined primary button in caseflow.
