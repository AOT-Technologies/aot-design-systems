---
version: alpha
name: AOT Technologies
description: Brand and product design system for AOT Technologies.
colors:
  primary: "#36C5F0"          # sky-blue — signature, the triangle
  primary-hover: "#33B9E2"    # sky-blue darkened 6% — primary button hover
  primary-dark: "#1A6E8E"     # darker sky-blue for light surfaces — heading accents
  on-primary: "#2C373C"       # gunmetal text on sky/amber
  secondary: "#2C373C"        # gunmetal — dark surfaces & solid controls
  on-secondary: "#FFFFFF"
  amber: "#ECB22E"            # yellow-red — the plus
  raspberry: "#E01E5A"        # the circle
  accent: "#2EB67D"           # sea-green — success accent
  surface: "#FFFFFF"
  surface-sunken: "#F5F6F7"   # app canvases & table headers
  surface-muted: "#ECEDEF"    # cultured
  text-primary: "#2C373C"
  text-secondary: "#696969"
  info-surface: "#E3F0F6"   # tint of blue-ncs #2F8AB7 (see Colors)
  success-surface: "#E4F5EE"
  warning-surface: "#FCF3DE"
  error-surface: "#FCE2EA"
  info-text: "#1A6E8E"        # status text & icons on light surfaces
  success-text: "#00714A"
  warning-text: "#805D00"
  error-text: "#AF1746"
  dark-surface: "#1D2629"     # dark theme — see Colors
  dark-surface-raised: "#2C373C"
  dark-surface-sunken: "#151C1F"
  dark-surface-muted: "#3A474D"
  dark-text-primary: "#ECEDEF"
  dark-text-secondary: "#B6BDC1"
  dark-info-surface: "#2C434E"
  dark-success-surface: "#2C4A46"
  dark-warning-surface: "#49493A"
  dark-error-surface: "#473340"
  dark-info-text: "#6CCBEE"
  dark-success-text: "#5CD0A0"
  dark-warning-text: "#ECB22E"
  dark-error-text: "#FF97B4"
typography:
  h1:
    fontFamily: Aron
    fontSize: 3rem            # 48px
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: -0.01em
  h2:
    fontFamily: Aron
    fontSize: 2.25rem         # 36px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: -0.005em
  h3:
    fontFamily: Poppins
    fontSize: 1.75rem         # 28px
    fontWeight: 500
    lineHeight: 1.2
  body:
    fontFamily: Poppins
    fontSize: 1.125rem        # 18px
    fontWeight: 400
    lineHeight: 1.55
  caption:
    fontFamily: Poppins
    fontSize: 0.875rem        # 14px
    fontWeight: 300
    lineHeight: 1.45
  cta:
    fontFamily: Poppins
    fontSize: 1rem            # 16px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.06em
  text-xs:
    fontSize: 0.75rem         # 12px — supporting size, not a full role
rounded:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 16px
  xl: 24px
  pill: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  space-3: 12px             # in-between steps keep their upstream names
  space-5: 20px
  space-10: 40px
  space-20: 80px
  space-24: 96px
shadows:
  xs: "0 1px 2px rgba(44, 55, 60, 0.06)"
  sm: "0 1px 3px rgba(44, 55, 60, 0.08), 0 1px 2px rgba(44, 55, 60, 0.06)"
  md: "0 4px 12px rgba(44, 55, 60, 0.08), 0 2px 4px rgba(44, 55, 60, 0.05)"
  lg: "0 12px 32px rgba(44, 55, 60, 0.12), 0 4px 8px rgba(44, 55, 60, 0.06)"
  dark-xs: "0 1px 2px rgba(12, 13, 13, 0.24)"
  dark-sm: "0 1px 3px rgba(12, 13, 13, 0.32), 0 1px 2px rgba(12, 13, 13, 0.24)"
  dark-md: "0 4px 12px rgba(12, 13, 13, 0.32), 0 2px 4px rgba(12, 13, 13, 0.2)"
  dark-lg: "0 12px 32px rgba(12, 13, 13, 0.48), 0 4px 8px rgba(12, 13, 13, 0.24)"
  focus: "0 0 0 2px #FFFFFF, 0 0 0 4px #2C373C"
  focus-inverse: "0 0 0 2px #2C373C, 0 0 0 4px #FFFFFF"
components:
  heading-accent:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-dark}"
    typography: "{typography.h1}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.cta}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.cta}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  button-outline:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    typography: "{typography.cta}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  button-outline-hover:
    backgroundColor: "{colors.primary-dark}"
    textColor: "{colors.on-secondary}"
  button-outline-inverse:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.cta}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  button-outline-inverse-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
  button-ghost:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    typography: "{typography.cta}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  button-danger:
    backgroundColor: "{colors.raspberry}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.cta}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  panel:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  badge-neutral:
    backgroundColor: "{colors.surface-muted}"
    textColor: "{colors.text-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
  badge-brand:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
  badge-success:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
  badge-warning:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
  badge-info-soft:
    backgroundColor: "{colors.info-surface}"
    textColor: "{colors.info-text}"
    rounded: "{rounded.pill}"
  badge-success-soft:
    backgroundColor: "{colors.success-surface}"
    textColor: "{colors.success-text}"
    rounded: "{rounded.pill}"
  badge-warning-soft:
    backgroundColor: "{colors.warning-surface}"
    textColor: "{colors.warning-text}"
    rounded: "{rounded.pill}"
  badge-error-soft:
    backgroundColor: "{colors.error-surface}"
    textColor: "{colors.error-text}"
    rounded: "{rounded.pill}"
  alert-info:
    backgroundColor: "{colors.info-surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  alert-success:
    backgroundColor: "{colors.success-surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  alert-warning:
    backgroundColor: "{colors.warning-surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  alert-error:
    backgroundColor: "{colors.error-surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  dark-page:
    backgroundColor: "{colors.dark-surface}"
    textColor: "{colors.dark-text-primary}"
  dark-card:
    backgroundColor: "{colors.dark-surface-raised}"
    textColor: "{colors.dark-text-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  dark-panel:
    backgroundColor: "{colors.dark-surface-sunken}"
    textColor: "{colors.dark-text-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  dark-link:
    backgroundColor: "{colors.dark-surface-raised}"
    textColor: "{colors.primary}"
  dark-button-secondary:
    backgroundColor: "{colors.dark-text-primary}"
    textColor: "{colors.secondary}"
    typography: "{typography.cta}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  dark-badge-neutral:
    backgroundColor: "{colors.dark-surface-muted}"
    textColor: "{colors.dark-text-secondary}"
    rounded: "{rounded.pill}"
  dark-badge-info-soft:
    backgroundColor: "{colors.dark-info-surface}"
    textColor: "{colors.dark-info-text}"
    rounded: "{rounded.pill}"
  dark-badge-success-soft:
    backgroundColor: "{colors.dark-success-surface}"
    textColor: "{colors.dark-success-text}"
    rounded: "{rounded.pill}"
  dark-badge-warning-soft:
    backgroundColor: "{colors.dark-warning-surface}"
    textColor: "{colors.dark-warning-text}"
    rounded: "{rounded.pill}"
  dark-badge-error-soft:
    backgroundColor: "{colors.dark-error-surface}"
    textColor: "{colors.dark-error-text}"
    rounded: "{rounded.pill}"
  tabs:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-secondary}"
    typography: "{typography.cta}"
---

## Overview

AOT's identity is **geometric, optimistic and digital-first**. The icon is built from three simple
shapes in three primary colours — a **sky-blue triangle**, a **raspberry circle** and a
**yellow-red plus** — and those shapes double as standalone graphic elements. The tone is clear and
confident without being loud: clean Poppins UI, characterful Aron for display, generous rounding,
cool low-spread shadows, and lots of white space.

**Voice.** Plain, direct, second-person ("Sign in to your workspace"). Confident and helpful, never
jargon-heavy or salesy. Address the user as **you**; the product/company is **we**. No exclamation
marks in product UI, and **no emoji** — iconography is line-icon SVG only.

**Product naming — lowercase, with one exception.** AOT's products are stylized in lower case in
*all* copy, headings, labels and UI, even at the start of a sentence: **caseflow**, **formsflow**,
**formsflow.ai**, **node-wire**, **m8flow**, **delphi**. The one exception is the **SLED360**
product suite, which always keeps its capitals. The company name **AOT Technologies** keeps its
capitals too.

## Colors

Three primaries are used freely across layout and collateral: sky-blue (`primary`), yellow-red
(`amber`) and raspberry. Sea-green (`accent`) is the success/positive accent. A gunmetal neutral
scale (`secondary` / `text-primary` `#2C373C` → `surface-muted` `#ECEDEF`) carries text and dark
surfaces.

Semantic status colours reuse the brand hues — success = sea-green, warning = yellow-red, error =
raspberry, info = blue-ncs — each paired with a soft surface tint (`*-surface`) for alert backgrounds.
Use the brand hues for fills and dots only. For status text and icons on light surfaces, use the
darker `*-text` colours. Never show a status by colour alone: pair it with an icon or a label.

**Rule from the brand book:** only **gunmetal-black (`on-primary`) or white** text may sit on the
core colours. The complementary palette (blue-ncs `#2F8AB7`, mid-blue `#78D7DD`, red `#921D21`,
pink `#F6BBC1`, orange `#FFA100`, yellow-crayola `#FFD57E`) is reserved **for brand illustrations
only — never for UI chrome**, so it is intentionally not exposed as UI tokens above.

Sky-blue is too light for text on light surfaces. For accent words in headings there, use the darker
`{colors.primary-dark}`; on dark surfaces, use `{colors.primary}`.

### Dark theme

Light is the default. Offer a dark theme only in product UI, and switch it with `data-theme="dark"`
on the root element. In the dark theme:

- Swap each surface, text and status colour for its `dark-*` version. Cards use
  `{colors.dark-surface-raised}` on a `{colors.dark-surface}` page.
- Use `{colors.primary}` for links, accent words in headings and outline button borders.
- Make secondary buttons light, as in `dark-button-secondary`. Primary and danger buttons don't change.
- Use `#3A474D` for card borders, `#4C5A61` for dividers and `#8A9398` for form control borders.
- Use the `dark-*` shadows and `{shadows.focus-inverse}`. Behind modals, use a
  `rgba(12,13,13,.6)` scrim.
- Keep sidebars gunmetal, and use the logo with white text.

## Typography

Three families, each with a clear job. Fallback for Aron & Poppins is **"Helvetica Neue", Arial** —
never a monospace fallback.

- **Aron** (`h1`, `h2`) — display headings, branded print, emphasis. Title Case.
- **Poppins** (`h3`, `body`, `caption`, `cta`) — UI and body, the digital-first default. Subheads
  (`h3`) are Title Case, in product UI too. Body and captions are Sentence case; buttons (`cta`) render **UPPERCASE** via `text-transform`
  (write source labels in sentence case, e.g. `New case`). `text-xs` is a supporting size for dense
  product UI only, never for body text. It's the smallest size: don't go below it.
- **JetBrains Mono** — numbers, IDs, figures and code snippets only, used **sparingly** (IDs like
  `AOT-2048`, SLAs like `99.98%`, deltas like `+12%`), with tabular figures. Never set words in
  mono, including eyebrows, labels, tags, captions, navigation and button text: use Poppins
  SemiBold for those, keeping any uppercase and letter-spacing.

## Layout

Spacing follows an **8-point grid** (`spacing.xs` → `spacing.3xl`). Use the `spacing.space-*` steps
when a layout needs a size between or beyond those. Layouts breathe: default
card padding is `lg` (24px) and screen padding is `xl` (32px). App canvases and table headers sit on
`surface-sunken`; everything else is clean white `surface`. No gradients, photographic hero washes or
textures — the flat vector brand illustrations supply colour and personality. Layout containers:
640 / 960 / 1200 / 1440px.

## Elevation & Depth

Shadows are **cool, gunmetal-tinted and low-spread**. Resting cards use `{shadows.xs}`/`{shadows.sm}`; overlays and hovers lift to
`{shadows.md}`/`{shadows.lg}`. Focus is a **2px gunmetal ring with a
2px white gap** (`{shadows.focus}`) on every focusable control; on dark surfaces, use
`{shadows.focus-inverse}`. Use these values exactly. No warm or heavy drop shadows, no glassmorphism. A
`rgba(44,55,60,.35–.4)` gunmetal scrim sits behind modals and slide-overs; interactive cards lift 2px.

**Motion** is quick and understated: 120ms / 200ms / 320ms durations with `ease-standard`
(`cubic-bezier(.4,0,.2,1)`) and `ease-out` (`cubic-bezier(.16,1,.3,1)`). Buttons scale to `0.97` on
press. On hover, primary buttons use `{colors.primary-hover}`; outline buttons fill with their border
colour and the label inverts; other variants
darken ~6%; icon-buttons scale to `0.92`; modals fade + scale from `0.96`. No
bounces, no infinite loops.

## Shapes

Rounding is soft, echoing the geometry of the icon: `xs` 4px, `sm` 8px, `md` 10px (chips/swatches),
`lg` 16px (cards/fields), `xl` 24px, and full `pill` (999px) on buttons and badges. Avatars and
status dots are circular (50%). Borders are 1px hairlines (`#D7DBDE`) for cards and dividers, 2px for
button outlines and control rings. Outline buttons use a `{colors.primary-dark}` border on light surfaces
and `{colors.primary}` on dark. Form controls use a darker `#7E878C` border so they stay visible; the optional accent card adds a 3px sky-blue top border.

**Iconography:** thin **line icons**, ~2px stroke, rounded caps/joins, on a 24×24 grid (Lucide-style),
inlined as SVG with `stroke="currentColor"` so they inherit text colour. Never emoji.

**Brand shapes:** the triangle, circle and plus have softened corners: the triangle's points and
the plus's arm ends are rounded. Always use the official artwork (the AOT Design System's
`assets/brand/shape-triangle.svg`, `shape-circle.svg`, `shape-plus.svg` and `aot-logo-icon.svg`),
placed as images or with their path data copied exactly into an inline SVG and resized with a
`scale` transform. Never redraw them with a polygon, crossed rectangles, a CSS `clip-path` or a
border trick: those come out sharp-cornered and off-brand.

## Components

- **Button** — `variant`: `primary` (sky-blue) · `secondary` (gunmetal) · `outline` ·
  `outline-inverse` (for dark surfaces) · `ghost` · `danger` (raspberry); `size`: `sm | md | lg`;
  `block`, `startIcon`, `endIcon`. Labels UPPERCASE. Outline buttons have no fill at rest.
- **IconButton** — icon-only action control.
- **Forms** — **Input** (`label`, `hint`, `error` → raspberry border, `size`, `startIcon`,
  `endIcon`), plus **Textarea**, **Select**, **Checkbox**, **Radio**, **Switch**.
- **Card** — `padding` (default 24), `interactive` (lift on hover), `accent` (sky-blue top border),
  `header`, `footer`.
- **Badge** — `variant`: `neutral | info | success | warning | error | brand`; `solid`, `dot`.
- **Tag**, **Avatar** (circular).
- **Alert** — `variant`: `info | success | warning | error`; `title`, `onClose`.
- **Tabs** — `items[{ id, label, icon? }]`, controlled `value` / `defaultValue`, `onChange`;
  underline bar with a sky-blue active indicator.
- **Logo** — official AOT lockups (horizontal / stacked / icon, light & white).

## Do's and Don'ts

- **Do** build with tokens (`var(--aot-sky-blue)`, `{colors.primary}`, `{rounded.pill}`) rather than
  hard-coded values, and compose the provided components.
- **Do** put only gunmetal-black or white text on the core colours.
- **Do** use the real logo, brand shape and illustration assets instead of redrawing them.
- **Don't** use the complementary palette for UI chrome — it is for brand illustrations only.
- **Don't** set sky-blue text on light surfaces. Use `{colors.primary-dark}` for heading accents.
- **Don't** use emoji, exclamation marks in product UI, gradients, photographic washes, or
  glassmorphism.
- **Don't** capitalise product names — caseflow, formsflow, m8flow, node-wire and delphi are always
  lowercase. Only the SLED360 product suite keeps its capitals.
- **Don't** set words in JetBrains Mono (eyebrows, labels, tags, captions, navigation or button
  text), or redraw the brand shapes.

<!-- Source: AOT Technologies Design System, a Design System artifact in Claude (https://claude.ai/artifact/YCmVtamuUv1XR4spQE447N); moved from Claude Design project 875c59c0-39ca-4f76-b742-061041f7f2ac on 2026-11-10. -->
