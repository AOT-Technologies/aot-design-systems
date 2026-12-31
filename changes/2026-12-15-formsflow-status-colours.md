# Change request: status colours

- **ID:** 2026-12-15-formsflow-status-colours
- **System:** formsflow
- **Requested by:** Tim
- **Status:** applied (2026-12-31)
- **Touches:** `systems/formsflow/src/semantic.json`, `systems/formsflow/src/DESIGN.prose.md`, `systems/formsflow/tokens/variables.json` (new export, Part A)

## Why

formsflow defines three colour roles (`primary`, `primary-hover`,
`on-primary`) and no status colours. Products built on formsflow need them for
pills, alerts, due-date chips and validation, and today each product picks its
own. caseflow's style audit (2026-12-15) moved caseflow's status colours onto
formsflow's existing ramps, so the values below are already in use in a
product built on formsflow and checked for contrast there.

**Why pink and yellow.** formsflow's palette shares its foundations with AOT
Technologies'. Five of its colour families (yellow, blue, green, orange and
pink) are AOT's hues, kept so the two brands can be drawn closer later; the
formsflow V8 palette page labels them AOT-Yellow, AOT-Blue and so on. Status
colours are where that shared foundation shows most: critical is pink and
warning is yellow, the same hues AOT uses for errors and warnings, so status
reads the same across products built on either system. Using pink for
critical also keeps formsflow's `red` free for uses that aren't statuses.

The formsflow V8 Figma file already has a `colour/semantic` collection
(mode `HEX`) with `critical/`, `warning/`, `error/` and `primary/` groups,
each with five slots (`surface`, `outline`, `selected`, `fill`, `shade`)
pointing at primitives. This request keeps that structure, changes the hues,
and adds `success/`.

## Proposed roles (light)

Each group keeps Figma's five slots. `shade` is the text slot (the darkest
step), `fill` is for dots, bars and borders, `surface` is the tint behind a
pill or alert, and `outline` and `selected` are for bordered and selected
states. Contrast is against `gray-white`.

| Group | surface | outline | selected | fill | shade (text) |
| --- | --- | --- | --- | --- | --- |
| `critical/` | `pink-100` | `pink-300` | `pink-500` | `pink-900` (4.66:1) | `pink-shade` (6.92:1) |
| `warning/` | `yellow-100` | `yellow-300` | `yellow-500` | `yellow-shade` (3.11:1) | `yellow-950` #805D00 (6.03:1), **new** |
| `success/` (new group) | `green-100` | `green-300` | `green-500` | `green-shade` (4.10:1) | `green-950` #00714A (6.07:1), **new** |
| `error/` | each slot aliases the same `critical/` slot (pink) | | | | |
| `primary/` (also info) | unchanged: `indigo-50` | `indigo-300` | `indigo-500` | `indigo-900` | `indigo-shade` |

Why each choice:

- **Fill and shade for yellow and green break Figma's "fill = 900, shade =
  shade" pattern on purpose.** `yellow-900` is 1.91:1 on white and
  `green-900` 2.59:1, too light for a mark (3:1). Their `shade` steps take
  the fill slot, and the new `950` steps take the text slot.
- **Status surfaces use the 100 step, not 50.** A 50 tint is barely visible
  on white (`pink-50` is 1.06:1), so a pill on a card would hardly show.
  `primary/surface` stays `indigo-50` for selected rows and info.
- **A new 950 step on every hue ramp.** Every ramp gets one, not only
  yellow and green, so the ramps keep the same steps (`gray` already has
  `gray-950`, and the `ai` gradient gets `ai/950`). Rule: each 950 keeps its family's OKLCH hue and chroma
  (chroma lowered only where needed to stay in sRGB), at whichever is darker:
  OKLCH lightness 0.08 below its `shade`, or the lightness where it reaches
  6:1 on white. So every 950 is at least one step darker than its shade and
  stays above 4.5:1 on its family's 100 tint.
- **Info** uses `primary/`; it needs no group of its own.
- **`error/` aliases `critical/`.** Use `error/` for a failure or validation
  message and `critical/` for a status's severity; they share one colour, as
  error and danger do in most design systems. Each `error/` slot points at
  its `critical/` variable, not at a primitive, so if formsflow later needs a
  separate severity step it re-points the alias and nothing is renamed.
  Orange can't be that step yet: at usable text and mark steps it is nearly
  the same colour as warning yellow (see decision 6).

Notes:

- The warning fill is 3.11:1 on white but drops under 3:1 on a grey page
  (`gray-50` and darker). Use it on white cards only, or pair it with an icon
  and label.
- A status colour is never the only sign of a status: always pair it with an
  icon or a label.

## Decisions

Made by Tim, 2026-12-16.

1. **Hues:** critical is pink and warning is yellow, for the shared-foundation
   reason in "Why". `red` stays free.
2. **Text steps:** add a `950` step to every hue ramp, by the rule in
   "Proposed roles"; warning and success text use `yellow-950` and
   `green-950`. 950 is the darkest step and sits after `shade`; the
   names keep their order (Tim, 2026-12-16).
3. **Names and structure:** follow Figma's `colour/semantic` pattern,
   `<group>/<slot>` with five slots; `semantic.json` writes them as
   `<group>-<slot>`. Add a `success/` group. Info reuses `primary/`.
   Status surfaces use the 100 step.
4. **Info background:** `indigo-50`, matching caseflow.
5. **Dark values:** out of scope; caseflow's derived system holds them.

6. **`error/` aliases `critical/`** (Tim, 2026-12-16), because for now error
   means a failure or validation message. Orange was considered and set
   aside: at the steps dark enough to use, orange and yellow are nearly the
   same colour (`orange-shade` and `yellow-shade` ΔE 3.7; an `orange-950`
   text step, #975100, would sit ΔE 4.0 from `yellow-950`; OKLab ×100, where
   under 15 reads as the same colour). If formsflow later wants an orange
   severity step between warning and critical (like GitHub Primer's
   `severe`), it needs its own request, with filled chips in `orange-900`
   and dark text, and an icon and label every time.

## Part A: upstream change (a person does this first)

1. In the formsflow V8 Figma file, `colour/semantic` collection:
   - `critical/*`: re-point from `red` to `pink` (100, 300, 500, 900, shade).
   - `warning/*`: re-point from `orange` to `yellow` (100, 300, 500, shade,
     950), with `fill` → `yellow/shade` and `shade` → `yellow/950`.
   - Add `success/*`: `green` 100, 300, 500, shade, 950, as in the table.
   - `error/*`: re-point each slot from `orange` to the matching `critical/`
     variable (`error/surface` → `critical/surface`, and so on).
   - `primary/*`: unchanged.
2. In the `colour` collection, add a `950` step to each hue ramp, then
   export `tokens/variables.json`:

   | Ramp | 950 | On white | On its 100 | ΔE from shade |
   | --- | --- | --- | --- | --- |
   | yellow | #805D00 | 6.03 | 5.65 | 16.3 |
   | red | #7C000B | 11.28 | 9.66 | 8.1 |
   | blue | #015577 | 8.18 | 7.27 | 8.0 |
   | indigo | #0D00A3 | 13.58 | 11.49 | 8.1 |
   | green | #00714A | 6.07 | 5.55 | 9.3 |
   | orange | #8C5701 | 6.04 | 5.63 | 15.3 |
   | cyan | #026886 | 6.31 | 5.70 | 8.2 |
   | purple | #6601A0 | 10.11 | 8.72 | 8.1 |
   | pink | #8D0134 | 9.60 | 8.19 | 8.2 |

   `gray` is unchanged: it already has `gray-950`.
3. Add the paint style `ff/color/ai/950`: a linear gradient from
   `indigo-950` #0D00A3 to `purple-950` #6601A0, matching how `ai/50` to
   `ai/shade` pair the indigo and purple steps. The `ai` gradients are paint
   styles, not variables, so they aren't in the token export. (Today's `ai`
   stops are typed hex values; binding them to the indigo and purple
   variables would keep them in step, but isn't part of this request.)
4. Check: the new export has each 950 above with that hex, and every other
   primitive named in this request with the same hex values.

## Part B: source edits

Add to `"colors"` in `systems/formsflow/src/semantic.json`.
`semantic.json` maps a role to a primitive, not to another role, so the
`error` entries name the same primitives as `critical`:

```json
"critical-surface": "pink-100",
"critical-outline": "pink-300",
"critical-selected": "pink-500",
"critical-fill": "pink-900",
"critical-shade": "pink-shade",
"error-surface": "pink-100",
"error-outline": "pink-300",
"error-selected": "pink-500",
"error-fill": "pink-900",
"error-shade": "pink-shade",
"warning-surface": "yellow-100",
"warning-outline": "yellow-300",
"warning-selected": "yellow-500",
"warning-fill": "yellow-shade",
"warning-shade": "yellow-950",
"success-surface": "green-100",
"success-outline": "green-300",
"success-selected": "green-500",
"success-fill": "green-shade",
"success-shade": "green-950",
"primary-surface": "indigo-50",
"primary-outline": "indigo-300",
"primary-selected": "indigo-500",
"primary-fill": "indigo-900"
```

`primary` and `primary-hover` already cover `primary/fill` and
`primary/shade`; `primary-fill` is added so every group has the same slots.

In `src/DESIGN.prose.md`, add the nine `950` steps to the
**Primitive ramp values** block (the `prose-ramp` check compares it with the
export). Below that block, add one line: "950 is the darkest step;
on hue ramps it sits after `shade`."

Keep the ramp order 50, 100, 300, 500, 700, 900, shade, 950. Renaming the
steps so the numbers sort by darkness (today's `shade` becoming `950`) was
considered and set aside: `indigo-shade` would change colour, and the
decisions and documents that name it as #1529C4 would quietly point at a
different indigo.

Then, under the semantic roles list in `## Colors`, add one line per group
saying where it's used and what each slot is for, plus the two rules from
Notes (never colour alone; warning fill on white only), and this one: use
`error` for a failure or validation message and `critical` for a status's
severity; they share one colour.

Also update the four existing passages that the new roles and steps make out of
date (added by Tim, 2026-12-31):

- **Overview:** the front matter also carries the status roles.
- **Colors, ramp description:** the nine hue families have 8 steps, not 7;
  `shade` is dark and `950` is the darkest, for text.
- **Colors, "Semantic roles are set":** the status roles live in the front
  matter too.
- **Do's and Don'ts, Visual:** add a "Do" to use the status roles for status,
  alerts and validation.

## Part C: build and verify

1. `make build SYSTEM=formsflow`.
2. `make verify`: every check passes for every system.
3. `git diff systems/formsflow/DESIGN.md`. Expect only the new colour roles in
   the front matter, the nine `950` steps and the new prose lines.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged formsflow.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

Each of these is its own request later:

- **Dark mode.** formsflow has none. caseflow derives dark status colours from
  the 500 steps (text) and 900 steps (fills), with tints mixed from each fill
  over the dark surface. Offer these when formsflow takes on dark mode.
- **A chart palette.** formsflow has none, and its ramps give only about six
  categorical colours that can be told apart. caseflow's is a starting point.
- **A monospace face.** caseflow uses JetBrains Mono.
