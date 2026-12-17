# Change request: add iconography guidance

- **ID:** 2026-12-10-formsflow-iconography
- **System:** formsflow
- **Requested by:** Tim
- **Status:** draft
- **Touches:** `systems/formsflow/src/DESIGN.prose.md`

## Why

`DESIGN.md` says nothing about icons. Agents building formsflow UI fall back
to drawing icons by hand or picking their own set and sizes. The caseflow
style audit found exactly that.

The guidance already exists in zeroheight Foundations › Iconography
(https://formsflow.zeroheight.com/styleguide/s/140529/p/565ee7, read
2026-12-10). It covers:

1. **Icon set.** Lucide, plus a small custom set.
2. **Sizes.** Five sizes, each with its own stroke: `icon-xs` 14px / 1.25px,
   `icon-sm` 16 / 1.50, `icon-md` 20 / 1.75 (default in buttons and
   navigation), `icon-lg` 24 / 2.00, `icon-xl` 28 / 2.25, with usage for each.
3. **Colour.** Icons inherit the text colour, plus a table of colours by
   context.
4. **Spacing.** 8px (`space-2`) between icon and label; icon-only buttons at
   least 32 × 32px.
5. **Rules.** Label by default; tooltip and `aria-label` on icon-only
   actions; one icon per concept; paths used as drawn; 3:1 contrast;
   `aria-hidden` on decorative icons; meaning never by colour alone; no
   in-between sizes or stroke overrides.

**Token gap.** None of the five icon sizes exists in the Figma exports.
`tokens/variables.json` has only `ff.color` and `ff.space`, and
`tokens/typography.json` only `ff.text-style`. There's no `icon` group and no
stroke values. So this request puts the sizes in prose (as the shadows
already are) and adds nothing to the front matter. See Open 1.

**Contrast conflict in the source.** zeroheight's colour table conflicts
with its own 3:1 rule. Measured against `gray-white` and `gray-50`:

| Context | Colour | On `gray-white` | On `gray-50` |
| --- | --- | --- | --- |
| Body text | `gray-800` | 8.86 | 8.64 |
| Muted | `gray-500` | **2.89** | **2.82** |
| Disabled | `gray-300` | 1.51 | 1.48 |
| Interactive | `indigo-700` | 4.45 | 4.33 |
| Interactive hover | `indigo-900` | 7.17 | 6.98 |
| Success | `green-900` | **2.59** | **2.53** |
| Warning | `orange-900` | **2.03** | **1.98** |
| Error / destructive | `red-900` | 5.62 | 5.48 |
| Info | `blue-900` | 3.86 | 3.76 |

Disabled is exempt under WCAG 2.1 (1.4.11). Muted, success and warning fail
on both light surfaces. See Open 3.

## Decisions

1. **Tim, 2026-12-10** (relayed by the caseflow alignment session): leaving
   iconography out of formsflow's `DESIGN.md` is an oversight. zeroheight has
   the guidance, and agents read `DESIGN.md`, so it belongs there.

**Open 1: sizes in prose or in the front matter.** No icon tokens exist in
the Figma export (see Token gap). The draft puts the five sizes and strokes
in prose only, sourced from zeroheight, and says they aren't front-matter
tokens. The alternative is to add them to the front matter. That needs a
person to add Figma variables and re-export, and the build script would
need to load them. The DESIGN.md format also has no icon group, so the
linter may warn. That alternative would be a separate request with a
Part A. Is prose-only right for now?

**Open 2: what the stroke values measure.** zeroheight gives strokes in px.
Lucide's `strokeWidth` is in its 24-unit viewBox, so it scales with size.
`strokeWidth={1.75}` on a 20px icon renders at about 1.46px. The draft reads
zeroheight's values as rendered px, which needs Lucide's
`absoluteStrokeWidth` (line marked **[Open 2]** in B1). If the values are
meant as viewBox units, delete that line and change "rendered" to
"`strokeWidth`" in the line above it. Which is it?

**Open 3: the colour table.** The draft includes zeroheight's table by ramp
name, without hexes, as one paragraph marked **[Open 3]** in B1. Three
entries fail the 3:1 rule in the same section. Options:
(a) keep the table as drafted, and let the 3:1 rule govern;
(b) drop the muted, success and warning rows until zeroheight resolves them;
(c) drop the table and keep only "inherit the parent's text colour".
Separately, the icon hover colour (`indigo-900`, which is `primary`)
differs from `primary-hover` (`indigo-shade`) for surfaces. This follows
zeroheight. Flag it if that wasn't intended.

**Open 4: the custom icon set.** zeroheight shows a custom set (Figma node
`21581:723`) but doesn't name the icons or say where developers get them.
The draft treats custom icons like the logo: supplied assets, never drawn.
Should the custom icons be listed by name, or a source named?

## Part A: upstream change

None for this request. These are prose edits only. `tokens/` and
`src/semantic.json` are untouched. Front-matter icon tokens, if Open 1 goes
that way, need their own request with a Figma step.

## Part B: source edits (`systems/formsflow/src/DESIGN.prose.md`)

Each find string matches exactly once (checked 2026-12-10).

**B1. New `## Iconography` section before `## Email`** (Decision 1). Find:
```
## Email

```
Replace (remove the `[Open 2]` and `[Open 3]` markers once those are
decided, and edit their lines as the decisions require):
````
## Iconography

Icons are functional. Use one only where it helps users spot an action, tell
content types apart or find their way. Don't add an icon as decoration.

**Icon set.** Use Lucide. formsflow also has a small custom set for concepts
Lucide doesn't cover. Treat icons like the logo: they're supplied assets.
Don't draw, trace or generate an icon, and don't mix in another set. If no
supplied icon fits a concept, leave a labelled placeholder and flag the gap.

**Sizes.** Use only these five. They aren't front-matter tokens yet, so take
the values from here. Each size has its own rendered stroke width:

```
icon-xs  14px · stroke 1.25px  badge indicators, dense table cells
icon-sm  16px · stroke 1.5px   inline with body text, table row actions
icon-md  20px · stroke 1.75px  buttons, navigation items, toolbar actions
icon-lg  24px · stroke 2px     page headers, section titles, empty states
icon-xl  28px · stroke 2.25px  marketing surfaces, feature callouts
```

[Open 2] Lucide scales `strokeWidth` with icon size. Set `absoluteStrokeWidth`
so the stroke renders at the width given.

- Use `icon-md` in buttons and navigation.
- Keep one size within a toolbar or group.
- Don't use in-between sizes or change a size's stroke width.

**Paths.** Use icon paths as drawn. Don't change proportions, add fills or
background fills, or combine icons into composites. Stroke width is the only
property that changes, and only with size.

**One icon per concept.** Use the same icon for a concept everywhere: in the
product and on marketing pages. Don't reuse an icon for another concept.

**Colour.** Icons inherit their parent's text colour. Set the colour on the
parent, never on the icon.

[Open 3] Where the context sets the colour, use: body text `gray-800`; muted
`gray-500`; disabled `gray-300`; interactive `indigo-700`; interactive hover
`indigo-900`; success `green-900`; warning `orange-900`; error or destructive
`red-900`; info `blue-900`.

**Spacing and targets.** Put spacing step `2` between an icon and its label,
measured from the icon's bounding box to the start of the text. Make
icon-only buttons at least 32 × 32px, whatever the icon size.

**Labels and accessibility.**
- Pair icons with a text label by default. Use an icon-only button only when
  the action is universally understood, or inside a labelled toolbar. When in
  doubt, add a label.
- Give every icon-only control a tooltip and an `aria-label` (or
  `aria-labelledby`) that names the action or status in plain language.
- Set `aria-hidden="true"` on an icon that repeats its label, so screen
  readers read only the label.
- Keep icons at 3:1 contrast or more against their background.
- Never rely on colour alone. The icon's shape or its label must carry the
  meaning too.

## Email

````

**B2. Do's and Don'ts, visual** (Decision 1). Find:
```
- Don't generate, redraw, or recolour the logo — reference the supplied asset, or flag it as missing.
```
Replace:
```
- Don't generate, redraw, or recolour the logo — reference the supplied asset, or flag it as missing.
- Don't draw icons or edit icon paths — use Lucide or a supplied custom icon, or flag it as missing.
```

## Part C: build and verify

1. `make build SYSTEM=formsflow`, then `make verify`. Every check must pass,
   with 0 errors and 0 warnings. (Dry run on a scratch copy, 2026-12-10,
   with the markers removed: all checks pass, including the linter on the
   new `## Iconography` heading.)
2. `git diff systems/formsflow/DESIGN.md`. Expect exactly these two changes:
   - a new `## Iconography` section between `## Components` and `## Email`;
   - one new bullet under Do's and Don'ts › Visual › Don't.

   The front matter doesn't change. The plugin copy
   (`plugins/formsflow-design/skills/formsflow-design-system/DESIGN.md`) changes the same way. Report
   anything else.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[formsflow]`.
2. Set **Status** above to `applied` with the date.
3. Summarise and wait for approval, then open a PR (per `CLAUDE.md`).

## Out of scope

- **Icon tokens in the front matter or Figma.** No `icon-*` variables exist
  in the export. Adding them is a design task and a separate request (Open 1).
- **Fixing zeroheight.** The failing contrast rows, and the typo "wit" for
  "with" under "Use icon paths as-is", are zeroheight edits.
- **Caseflow's move to Lucide.** That's batch B9 in caseflow's
  `docs/style-audit/shaping.md`, in the caseflow repo.
- **zeroheight's `ff.color.*` and `space-*` names.** The draft maps them to
  `DESIGN.md`'s ramp names and spacing steps.
- **Figma frame border weights** on the zeroheight page (0.88px and 1px).
  They're the specimen frames' borders, not icon strokes.
