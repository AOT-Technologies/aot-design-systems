# Change request: status text colours, control borders and the focus ring

- **ID:** 2026-12-29-aot-status-text-borders-focus
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-29)
- **Touches:** `systems/aot/DESIGN.md` (front matter and prose)

## Why

Three parts of AOT's interface are too faint on light backgrounds. WCAG 2.2 asks
for 4.5:1 for text this size, and 3:1 for icons, control borders and focus rings.

| Part | Today | On white |
| --- | --- | --- |
| Status colours as text or icons | Green `#2EB67D`, amber `#ECB22E`, blue `#2F8AB7` | 2.59:1, 1.91:1, 3.86:1 |
| Error text on its own tint | Raspberry `#E01E5A` on `#FCE2EA` | 3.82:1 on the tint |
| Form field border | `#D7DBDE` | 1.39:1 |
| Checkbox and radio border | `#B6BDC1` | 1.90:1 |
| Focus ring | Sky-blue at 35% opacity | 1.29:1 |

The gaps came up in an audit of the node-wire playground's design tokens
(December 2026).

### Findings from the artifact (read-only, 2026-12-29)

Read from `project/tokens.json` and `project/components/bundle.js`, version
`1798576021-6538`:

- **Badge and Alert already work around the status colours.** They use a darker
  green (`#1B7A53`) and amber (`#9A6B12`) written directly in the code. The amber
  is only 4.24:1 on its tint. The soft brand Badge uses a dark blue (`#1A6E8E`).
- **The solid success Badge** sets white text on sea-green (2.59:1). `DESIGN.md`
  already says gunmetal (4.71:1). The solid info Badge sets white on blue
  (3.86:1).
- **Button, IconButton, Switch and Tabs have no focus style of their own.** They
  fall back to the browser's, although the artifact's `--shadow-focus` is
  described as the ring "on every focusable control".

## Decisions

1. **Success, warning and error text use the colours proposed for formsflow** in
   `2026-12-15-formsflow-status-colours` (Tim, 2026-12-29). This is a deliberate
   exception to the rule against copying values between systems, so that statuses
   read the same in both brands. The two systems stay separate: a later change to
   one doesn't change the other.

   | Token | Value | White | `surface-sunken` | `surface-muted` | Own tint |
   | --- | --- | --- | --- | --- | --- |
   | `success-text` | `#00714A` | 6.07:1 | 5.61:1 | 5.18:1 | 5.37:1 |
   | `warning-text` | `#805D00` | 6.03:1 | 5.57:1 | 5.15:1 | 5.46:1 |
   | `error-text` | `#AF1746` | 6.92:1 | 6.40:1 | 5.91:1 | 5.67:1 |

2. **Info text is `#1A6E8E`** (Tim, 2026-12-29), the dark blue already in AOT's
   brand Badge: 5.73:1 on white, 5.30:1 on `surface-sunken`, 4.89:1 on
   `surface-muted` and 4.93:1 on its tint. formsflow's info colour is its own
   indigo, which isn't an AOT colour. `#015577`, the dark step the formsflow
   request adds to the blue both systems share, was considered and set aside: it
   is much darker than the other status colours.
3. **Form controls use a `#7E878C` border** (Tim, 2026-12-29): 3.66:1 on white,
   3.39:1 on `surface-sunken` and 3.13:1 on `surface-muted`. `#858D92` (2.88:1 on
   `surface-muted`) and the existing `#696969` (5.49:1, heavier) were considered.
4. **The focus ring is 2px gunmetal with a 2px white gap** (Tim, 2026-12-29):
   12.22:1 on white. Dark surfaces use a white ring with a gunmetal gap. A dark
   blue ring on light surfaces was considered.
5. **Solid badges** (Tim, 2026-12-29): the solid success Badge uses gunmetal text,
   as `DESIGN.md` already says, and the solid info Badge uses the info text colour
   as its fill.

Previews of each decision are in
`changes/images/2026-12-29-aot-status-text-borders-focus/`.

## Part A: upstream change (done 2026-12-29)

Made in the AOT Design System artifact in Claude by Tim, then checked read-only by
Claude Code on 2026-12-29 (version `1798578846-770b`).

**A1. `project/tokens.json`: add these tokens.**

| Token | Value | Usage |
| --- | --- | --- |
| `status-success-text` | `#00714A` | Success text and icons on light surfaces and `status-success-surface`. |
| `status-warning-text` | `#805D00` | Warning text and icons on light surfaces and `status-warning-surface`. |
| `status-error-text` | `#AF1746` | Error text and icons on light surfaces and `status-error-surface`. |
| `status-info-text` | `#1A6E8E` | Info text and icons on light surfaces and `status-info-surface`. |
| `border-control` | `#7E878C` | Borders of form controls. At least 3:1 on every light surface. |
| `shadow-focus-inverse` | `0 0 0 2px #2C373C, 0 0 0 4px #FFFFFF` | Focus ring on dark surfaces. |

**A2. `project/tokens.json`: change these tokens.**

| Token | From | To |
| --- | --- | --- |
| `shadow-focus` | `0 0 0 3px rgba(54, 197, 240, 0.35)` | `0 0 0 2px #FFFFFF, 0 0 0 4px #2C373C` |
| `border-focus` | `{aot-sky-blue}` | `{aot-gunmetal}` |

Update the usage notes of `status-success`, `status-warning`, `status-error` and
`status-info` to say they are for fills and dots, not for text or icons on light
surfaces. Update `border-default` to say it is for dividers, not fields.

**A3. Components (`project/components/src/`, then rebuild the bundle).**

| Component | Change |
| --- | --- |
| Badge, soft | Text and dot use the matching `--status-*-text` token, replacing `#1B7A53`, `#9A6B12`, `--status-error` and `--status-info` |
| Badge, solid | Success text becomes gunmetal. Info fill becomes `--status-info-text` |
| Alert | Icon and left border use the matching `--status-*-text` token |
| Input, Select, Textarea | Border uses `--border-control`. Error border and message use `--status-error-text` |
| Checkbox, Radio | Border uses `--border-control` |
| Switch | Off track uses `--border-control` |
| Button, IconButton, Switch, Tabs | Show `--shadow-focus` on `:focus-visible` |

**A4. `project/README.md`, Visual foundations.** Update the Colour, Shadows and
Borders paragraphs with the same meaning as B4, B5 and B6.

**Claude Code checks before going further.** Stop and report if any check fails:

- Every token in A1 and A2 has the value in its table.
- Each value in Part B matches the artifact exactly.

## Part B: source edits (`systems/aot/DESIGN.md`)

Each find string must match exactly once.

**B1. Status text colours.** Find:
```
  error-surface: "#FCE2EA"
```
Replace:
```
  error-surface: "#FCE2EA"
  info-text: "#1A6E8E"        # status text & icons on light surfaces
  success-text: "#00714A"
  warning-text: "#805D00"
  error-text: "#AF1746"
```

**B2. Focus ring.** Find:
```
  focus: "0 0 0 3px rgba(54, 197, 240, 0.35)"
```
Replace:
```
  focus: "0 0 0 2px #FFFFFF, 0 0 0 4px #2C373C"
  focus-inverse: "0 0 0 2px #2C373C, 0 0 0 4px #FFFFFF"
```

**B3. Soft badges.** These are the Badge component's default style, which
`DESIGN.md` doesn't describe yet. Find:
```
  alert-info:
```
Replace:
```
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
```

**B4. Colors prose.** Find:
```
raspberry, info = blue-ncs — each paired with a soft surface tint (`*-surface`) for alert backgrounds.
```
Replace:
```
raspberry, info = blue-ncs — each paired with a soft surface tint (`*-surface`) for alert backgrounds.
Use the brand hues for fills and dots only. For status text and icons on light surfaces, use the
darker `*-text` colours. Never show a status by colour alone: pair it with an icon or a label.
```

**B5. Focus prose.** Find:
```
`{shadows.md}`/`{shadows.lg}`. Focus is a **3px sky-blue ring**
(`{shadows.focus}`). Use these values exactly. No warm or heavy drop shadows, no glassmorphism. A
```
Replace:
```
`{shadows.md}`/`{shadows.lg}`. Focus is a **2px gunmetal ring with a
2px white gap** (`{shadows.focus}`) on every focusable control; on dark surfaces, use
`{shadows.focus-inverse}`. Use these values exactly. No warm or heavy drop shadows, no glassmorphism. A
```

**B6. Shapes prose.** Find:
```
button outlines and control rings; the optional accent card adds a 3px sky-blue top border.
```
Replace:
```
button outlines and control rings. Form controls use a darker `#7E878C` border so they stay visible; the optional accent card adds a 3px sky-blue top border.
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy of `DESIGN.md`).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect exactly:
   - four `*-text` colours (B1);
   - `shadows.focus` changed and `shadows.focus-inverse` added (B2);
   - four soft badge components (B3);
   - the Colors, Elevation & Depth and Shapes prose edits (B4 to B6).

   Report anything else. The plugin copy under `plugins/aot-design/` should show
   the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- **The outlined button's border:** see
  `2026-11-17-aot-outlined-button`. The control border here would be one more
  option for it.
- **A blue for headline accent words:** see
  `2026-11-18-aot-headline-accent-blue`. The info text colour here would be one
  more option for it.
- **Link text** (`--text-link`, 3.86:1 on white) and **the Switch's green "on"
  track** (2.59:1 against white). Both are also too faint, and need their own
  decision.
- A dark theme.
- formsflow.ai: a separate system, not affected.
