# Change request: define the outlined button

- **ID:** 2026-11-17-aot-outlined-button
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-29)
- **Touches:** `systems/aot/DESIGN.md` (three new button components;
  Elevation & Depth, Shapes and Components prose)

## Why

The outlined button is the most common button on aot-technologies.com, but
the design system describes it three different ways, and none of them
matches the site. The 2025 brand style guide doesn't define buttons, so it
can't settle this.

**Where this came from.** In the November 2026 website audit (finding F-26),
every button on the homepage and the 18 Products and Solutions pages was
measured at 1440px on 17 November 2026. Of its 126 buttons, 56 are
outlined:

| Labels | Buttons | Where |
| --- | --- | --- |
| Gunmetal `#2C373C` on light backgrounds | 28 | The header "Talk To Us" (every page), "Tell Me More" (delphi), "All Projects" and in-page "Talk to Us" links |
| White `#FFFFFF` on dark backgrounds | 26 | The hero CTA ("Let's Get Started", 15 buttons on 14 pages; "Talk To An Expert" on delphi and node-wire), "ALL CASE STUDIES", "Read Article", "Go to Github" |
| Light grey `#ECEDEF` on a dark background | 2 | SLED360's two audience buttons |

All 56 have no fill, a **1px sky-blue (`#36C5F0`) border** and a fully
rounded pill shape. Their labels are Poppins Medium 500, 14px, in mixed case.
The website itself isn't part of this request.

**How the design system describes the outlined button today:**

| Source | Fill | Border | Label |
| --- | --- | --- | --- |
| `DESIGN.md` front matter (`components.button-outline`) | White (`{colors.surface}`) | Not stated | Gunmetal (`{colors.text-primary}`), CTA type |
| `DESIGN.md` Shapes prose | Not stated | "2px for button outlines", colour not stated | Not stated |
| Upstream `project/components/actions/Button.jsx` (read 2026-11-17) | Transparent | 2px `--border-strong` (`#B6BDC1`) | Gunmetal, CTA type |
| Website | None | 1px `#36C5F0` | Gunmetal on light backgrounds, white on dark |

Neither `DESIGN.md` nor upstream defines an outlined button for dark
backgrounds, which is where 26 of the site's outlined buttons are.

**Contrast.** Measured against WCAG 2.2 SC 1.4.11 (non-text contrast,
3:1):

| Border | On white | On gunmetal |
| --- | --- | --- |
| Sky-blue `#36C5F0` (website) | 2.02:1 | 6.05:1 |
| `--border-strong` `#B6BDC1` (upstream) | 1.90:1 | Not measured |

Both borders fall below 3:1 on white.

**Hover.** `DESIGN.md` says every button except the primary one darkens by about
6%. An outlined button has no fill to darken, so the change is almost invisible.

**Format constraints.** These were checked on a throwaway copy of
`DESIGN.md` with the pinned linter (`@google/design.md` 0.4.0), and
`make verify` treats any warning as a failure:

- `borderColor` and `borderWidth` aren't valid component sub-tokens (warning
  `broken-ref`). The valid ones are `backgroundColor`, `textColor`,
  `typography`, `rounded`, `padding`, `size`, `height` and `width`. So the
  border has to be described in prose, not in the front matter.
- A transparent `backgroundColor` triggers a `contrast-ratio` warning. The
  front matter needs a real fill colour, such as the surface the button sits
  on.

## Decisions

All made by Tim on 2026-12-29.

1. **Border colour:** `#1A6E8E` on light surfaces, sky-blue `#36C5F0` on dark.

   | Option | Light: border on white | Dark: border on gunmetal |
   | --- | --- | --- |
   | **Chosen: blue** | `#1A6E8E`, 5.73:1 | `#36C5F0`, 6.05:1 |
   | Grey | `#7E878C`, 3.66:1 | `#36C5F0`, 6.05:1 |
   | Gunmetal and white | `#2C373C`, 12.22:1 | `#FFFFFF`, 12.22:1 |

2. **Border width:** 2px, as upstream and `DESIGN.md` already have it.
3. **Fill:** none at rest. The front matter records the surface the button sits
   on, because of the format constraint above.
4. **Dark surfaces:** add a version with a white label, called
   `button-outline-inverse` here and `outline-inverse` upstream.
5. **Contrast:** settled by Decision 1. Both borders reach 3:1.
6. **Hover:** the button fills with its border colour and the label inverts.

   | Surface | Fill | Label | Contrast |
   | --- | --- | --- | --- |
   | Light | `#1A6E8E` | White | 5.73:1 |
   | Dark | `#36C5F0` | Gunmetal | 6.05:1 |

`#1A6E8E` is the `primary-dark` colour added by request
`2026-11-18-aot-headline-accent-blue`. **Apply that request first.**

## Part A: upstream change (done 2026-12-29)

Made in the AOT Design System artifact by Tim, then checked read-only by
Claude Code (version `1798585038-f7fd`).

In the AOT Design System artifact in Claude, change the Button component:

| Property | `outline` | `outline-inverse` (new) |
| --- | --- | --- |
| Background | `transparent` (unchanged) | `transparent` |
| Border | `2px solid var(--color-brand-dark)` | `2px solid var(--color-brand)` |
| Label | `var(--aot-gunmetal)` (unchanged) | `var(--aot-white)` |
| Hover background | `var(--color-brand-dark)` | `var(--color-brand)` |
| Hover label | `var(--aot-white)` | `var(--aot-gunmetal)` |
| Focus ring | `var(--shadow-focus)` (unchanged) | `var(--shadow-focus-inverse)` |

- The hover replaces the `brightness(0.94)` filter for these two variants.
  Pressed and disabled don't change, and a disabled button has no hover.
- Add `outline-inverse` to Button's documentation and preview.
- `project/tokens.json`: extend the usage note of `color-brand-dark` to "Darker
  sky-blue for light surfaces: accent words in headings, and the outline
  button's border and hover fill. Use color-brand on dark surfaces." In
  the `border-strong` note, change "Outline button borders and stronger
  dividers." to "Stronger dividers."
- `project/README.md`, Hover / press states, add: "Outline buttons fill with
  their border colour, and the label inverts."

**Claude Code checks before going further.** Stop and report if `Button`
doesn't match the table above, or if `color-brand-dark` isn't `#1A6E8E`.

## Part B: source edits (`systems/aot/DESIGN.md`)

Each find string matches exactly once (checked 2026-12-29).

**B1. Hover and dark-surface components.** Find:
```
  button-ghost:
```
Replace:
```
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
```

**B2. Hover prose (Elevation & Depth).** Find:
```
press. On hover, primary buttons use `{colors.primary-hover}`; other variants
darken ~6%; icon-buttons scale to `0.92`; modals fade + scale from `0.96`. No
```
Replace:
```
press. On hover, primary buttons use `{colors.primary-hover}`; outline buttons fill with their border
colour and the label inverts; other variants
darken ~6%; icon-buttons scale to `0.92`; modals fade + scale from `0.96`. No
```

**B3. Border prose (Shapes).** Find:
```
button outlines and control rings. Form controls use a darker `#7E878C` border so they stay visible; the optional accent card adds a 3px sky-blue top border.
```
Replace:
```
button outlines and control rings. Outline buttons use a `{colors.primary-dark}` border on light surfaces
and `{colors.primary}` on dark. Form controls use a darker `#7E878C` border so they stay visible; the optional accent card adds a 3px sky-blue top border.
```

**B4. Button prose (Components).** Find:
```
- **Button** — `variant`: `primary` (sky-blue) · `secondary` (gunmetal) · `outline` · `ghost` ·
  `danger` (raspberry); `size`: `sm | md | lg`; `block`, `startIcon`, `endIcon`. Labels UPPERCASE.
```
Replace:
```
- **Button** — `variant`: `primary` (sky-blue) · `secondary` (gunmetal) · `outline` ·
  `outline-inverse` (for dark surfaces) · `ghost` · `danger` (raspberry); `size`: `sm | md | lg`;
  `block`, `startIcon`, `endIcon`. Labels UPPERCASE. Outline buttons have no fill at rest.
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy of `DESIGN.md`).
2. `make verify`: every check passes for every system. In particular, no
   `broken-ref` or `contrast-ratio` warnings on the button components.
3. `git diff systems/aot/DESIGN.md`. Expect exactly: the B1 to B4 edits. Report anything else. The plugin copy under
   `plugins/aot-design/` should show the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- Any change to the website.
- The `ghost` button, which has the same faint hover.
- `IconButton`'s outline variant.
- formsflow.ai: a separate system with its own buttons. Not affected.
