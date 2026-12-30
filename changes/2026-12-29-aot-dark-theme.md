# Change request: dark theme

- **ID:** 2026-12-29-aot-dark-theme
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-29)
- **Touches:** `systems/aot/DESIGN.md` (front matter and prose)

## Why

AOT's design system has only a light theme, so a product that offers a dark one
has to make up its own colours. The node-wire playground does. An audit of its
design tokens (December 2026) found this gap, and it is the last one open.

### Findings from the artifact (read-only, 2026-12-29)

Read from the AOT Design System artifact, version `1798585038-f7fd`:

- **`project/tokens.json` lists one theme, `light`.** Its format supports a
  second one: a colour or shadow can hold a value for each theme, and the
  compiled `tokens.css` applies them under `[data-theme="dark"]`.
- **Most components need no code change**, because they already use the semantic
  tokens (`--surface-*`, `--text-*`, `--border-*`, `--status-*`).
- **Four have fixed colours** that would fail in dark: Button, IconButton, Badge
  and Logo.

## Decisions

1. **Gunmetal cards on a darker page** (Tim, 2026-12-29). A gunmetal page with
   lighter cards, and a near-black theme, were considered. This direction came
   with:
   - a light secondary button with a gunmetal label, because a gunmetal button
     disappears against gunmetal cards;
   - a sidebar that stays gunmetal in both themes.
2. **The colours in A1** (Tim, 2026-12-29). The form border is `#8A9398`, slightly
   darker than `#97A0A4`, so that the Switch's white knob stays visible on it.
3. **Four new upstream tokens** (Tim, 2026-12-29): `color-solid`, `text-on-solid`,
   `color-brand-surface` and `logo-text`. They replace fixed colours in Button,
   IconButton, Badge and Logo.
4. **`DESIGN.md` lists the dark colours as `dark-*` entries** (Tim, 2026-12-29),
   so that the linter can check their contrast. A table in the prose was
   considered.

Previews are in `changes/images/2026-12-29-aot-dark-theme/`: the three directions
as mock-ups, and the components with the changes in Part A.

### Contrast

Text needs 4.5:1. Control borders need 3:1.

| Dark colour | Sunken `#151C1F` | Page `#1D2629` | Raised `#2C373C` | Muted `#3A474D` | Own tint |
| --- | --- | --- | --- | --- | --- |
| Main text `#ECEDEF` | 14.72 | 13.17 | 10.43 | 8.19 | |
| Secondary text `#B6BDC1` | 9.06 | 8.11 | 6.42 | 5.04 | |
| Placeholder `#97A0A4` | 6.47 | 5.79 | 4.58 | 3.60 | |
| Links and accent words `#36C5F0` | 8.54 | 7.64 | 6.05 | 4.75 | 4.55 |
| Success text `#5CD0A0` | 9.02 | 8.07 | 6.39 | 5.02 | 5.05 |
| Warning text `#ECB22E` | 9.01 | 8.06 | 6.38 | 5.01 | 4.78 |
| Error text `#FF97B4` | 8.49 | 7.59 | 6.01 | 4.72 | 5.69 |
| Info text `#6CCBEE` | 9.37 | 8.38 | 6.64 | 5.22 | 5.65 |
| Form border `#8A9398` | 5.51 | 4.93 | 3.90 | 3.07 | |

The one miss is placeholder text on the muted surface, where fields don't
normally sit.

## Part A: upstream change (done 2026-12-29)

Made in the AOT Design System artifact by Tim, then checked read-only by
Claude Code (version `1798587744-310f`).

In the AOT Design System artifact in Claude. The light theme must not change.

**A1. `project/tokens.json`: add a `dark` theme** (`{"id": "dark", "name":
"Dark"}`) after `light`, and give these tokens a dark value. Keep each light
value as it is. Tokens not listed are the same in both themes.

| Token | Dark value |
| --- | --- |
| `surface-page` | `#1D2629` |
| `surface-raised` | `{aot-gunmetal}` |
| `surface-sunken` | `#151C1F` |
| `surface-muted` | `#3A474D` |
| `text-primary` | `{aot-cultured}` |
| `text-secondary` | `#B6BDC1` |
| `text-link` | `{aot-sky-blue}` |
| `border-subtle` | `#3A474D` |
| `border-default` | `#4C5A61` |
| `border-strong` | `#647379` |
| `border-control` | `#8A9398` |
| `border-focus` | `{aot-white}` |
| `color-brand-dark` | `{aot-sky-blue}` |
| `status-success-surface` | `#2C4A46` |
| `status-warning-surface` | `#49493A` |
| `status-error-surface` | `#473340` |
| `status-info-surface` | `#2C434E` |
| `status-success-text` | `#5CD0A0` |
| `status-warning-text` | `{aot-yellow-red}` |
| `status-error-text` | `#FF97B4` |
| `status-info-text` | `#6CCBEE` |
| `shadow-xs` | `0 1px 2px rgba(12, 13, 13, 0.24)` |
| `shadow-sm` | `0 1px 3px rgba(12, 13, 13, 0.32), 0 1px 2px rgba(12, 13, 13, 0.24)` |
| `shadow-md` | `0 4px 12px rgba(12, 13, 13, 0.32), 0 2px 4px rgba(12, 13, 13, 0.2)` |
| `shadow-lg` | `0 12px 32px rgba(12, 13, 13, 0.48), 0 4px 8px rgba(12, 13, 13, 0.24)` |
| `shadow-focus` | `0 0 0 2px #2C373C, 0 0 0 4px #FFFFFF` |

Update usage notes that describe only the light value. For `color-brand-dark`,
say that it becomes sky-blue in the dark theme.

**A2. `project/tokens.json`: add these tokens.** Each light value is the colour
the component already uses.

| Token | Light | Dark | Usage |
| --- | --- | --- | --- |
| `color-solid` | `{aot-gunmetal}` | `{aot-cultured}` | Fill of secondary buttons and solid icon buttons. |
| `text-on-solid` | `{aot-white}` | `{aot-gunmetal}` | Text on `color-solid`, on a filled outline button and on the solid info Badge. |
| `color-brand-surface` | `#E1F5FD` | `#2E4C57` | Soft brand fill behind `color-brand-dark` text. |
| `logo-text` | `{aot-gunmetal}` | `{aot-white}` | The logo's wordmark. |

**A3. Components (`project/components/src/`, then rebuild the bundle).**

| Component | Change |
| --- | --- |
| Button, `secondary` | Fill and border use `--color-solid`; label uses `--text-on-solid` |
| Button, `outline` | Label uses `--text-primary`; label on hover uses `--text-on-solid` |
| Button, `ghost` | Label uses `--text-primary` |
| IconButton | `solid` uses `--color-solid` and `--text-on-solid`; `ghost` icon uses `--text-secondary`; `outline` icon uses `--text-primary` |
| Badge, soft | `neutral` text uses `--text-secondary`; `brand` uses `--color-brand-dark` on `--color-brand-surface` |
| Badge, solid | `info` text uses `--text-on-solid` |
| Logo | New default `tone="auto"` uses `--logo-text`; `dark` and `light` stay fixed |

Update the Logo's type and guidelines to list `auto`.

**A4. `project/components/bundle.css`: add at the end.**

```css
[data-theme="dark"] { color-scheme: dark; }
[data-theme="dark"] ::placeholder { color: var(--text-muted); opacity: 1; }
```

**A5. `project/README.md`, Visual foundations.** Add a "Dark theme" paragraph
with the same meaning as B4.

**Claude Code checks before going further.** Stop and report if any check fails:

- Every token in A1 and A2 has the values in its table, and no light value
  changed.
- Each value in Part B matches the artifact exactly.
- The components look the same as before in the light theme.

## Part B: source edits (`systems/aot/DESIGN.md`)

Each find string must match exactly once.

**B1. Dark colours.** Find:
```
  error-text: "#AF1746"
```
Replace:
```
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
```

**B2. Dark shadows.** Find:
```
  focus: "0 0 0 2px #FFFFFF, 0 0 0 4px #2C373C"
```
Replace:
```
  dark-xs: "0 1px 2px rgba(12, 13, 13, 0.24)"
  dark-sm: "0 1px 3px rgba(12, 13, 13, 0.32), 0 1px 2px rgba(12, 13, 13, 0.24)"
  dark-md: "0 4px 12px rgba(12, 13, 13, 0.32), 0 2px 4px rgba(12, 13, 13, 0.2)"
  dark-lg: "0 12px 32px rgba(12, 13, 13, 0.48), 0 4px 8px rgba(12, 13, 13, 0.24)"
  focus: "0 0 0 2px #FFFFFF, 0 0 0 4px #2C373C"
```

**B3. Dark components.** Find:
```
  tabs:
```
Replace:
```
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
```

**B4. Dark theme prose.** Find:
```
`{colors.primary-dark}`; on dark surfaces, use `{colors.primary}`.
```
Replace:
```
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
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy of `DESIGN.md`).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect only additions:
   - 14 `dark-*` colours (B1);
   - four `dark-*` shadows (B2);
   - 10 `dark-*` components (B3);
   - the "Dark theme" section under Colors (B4).

   Report anything else. The plugin copy under `plugins/aot-design/` should show
   the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- **The sample website and caseflow screens in the artifact.** They have their
  own fixed colours.
- **Dark versions of the brand illustrations.**
- **Checkbox and Radio never looked selected**, in either theme, because their
  resting colours were set inline and overrode their "checked" styles. This was
  an existing bug, fixed separately in the artifact on 2026-12-29. `DESIGN.md`
  doesn't change for it.
- **Colours that are already too faint in the light theme:** link text (3.86:1)
  and the Switch's green "on" track (2.59:1).
- **Moving the node-wire playground to these colours.**
- formsflow.ai: a separate system, not affected.
