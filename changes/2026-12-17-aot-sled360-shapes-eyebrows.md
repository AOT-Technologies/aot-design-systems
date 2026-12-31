# Change request: SLED360 naming, brand shapes and mono labels

- **ID:** 2026-12-17-aot-sled360-shapes-eyebrows
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-17)
- **Touches:** `systems/aot/DESIGN.md` (prose only)

## Why

Three rules changed upstream in the AOT Technologies Design System artifact
in Claude (https://claude.ai/artifact/YCmVtamuUv1XR4spQE447N) on 2026-12-16
and 2026-12-17. `systems/aot/DESIGN.md` doesn't have them yet:

1. **SLED360 is the named exception to lowercase product names.** The
   artifact's README now lists all six products and says SLED360, a product
   suite, keeps its capitals. This matches aot-technologies.com, which writes
   "SLED360" everywhere except URLs. `DESIGN.md` says every product is
   lowercase with no exception, and its Don't line names only three products.
2. **Brand shapes come from the asset files, never a redraw.** The triangle,
   circle and plus have softened corners. Hand-built versions (an SVG
   polygon, crossed rectangles, a CSS `clip-path`) come out sharp-cornered,
   and generated work has been doing this. The artifact's README (Iconography)
   now requires the official shape files, or their path data copied exactly.
3. **JetBrains Mono is for numbers and data, not words.** Eyebrows and other
   text labels set in mono have been corrected to Poppins SemiBold in the
   artifact's slide deck template and Messaging cards. `DESIGN.md` says mono
   is for "numeric and code accents only" but doesn't name the common
   mistake.

## Decisions

All made by Tim.

1. **SLED360 keeps its capitals** as the one exception to the lowercase rule,
   because it's a product suite (2026-12-16).
2. **Eyebrows and text labels use Poppins SemiBold**, keeping their uppercase
   and letter-spacing. Numbers, IDs, figures and code stay in JetBrains Mono
   (2026-12-16 and 2026-12-17).
3. **Brand shapes always use the official artwork**, never a redraw
   (2026-12-17).

## Part A: upstream change

Not needed: all three are already in the artifact (README sections Content
fundamentals and Iconography, the Messaging cards and the slide deck
template). No token values change.

## Part B: source edits

All in `systems/aot/DESIGN.md`. Each find string must match exactly once.

**B1. Product naming paragraph (Overview).** Find:
```
**Product naming — always lowercase.** AOT's products are stylized in lower case in *all* copy,
headings, labels and UI, even at the start of a sentence: **caseflow**, **formsflow**,
**formsflow.ai**, **node-wire**, **m8flow**, **delphi**. Only the company name **AOT Technologies**
keeps its capitals.
```
Replace:
```
**Product naming — lowercase, with one exception.** AOT's products are stylized in lower case in
*all* copy, headings, labels and UI, even at the start of a sentence: **caseflow**, **formsflow**,
**formsflow.ai**, **node-wire**, **m8flow**, **delphi**. The one exception is the **SLED360**
product suite, which always keeps its capitals. The company name **AOT Technologies** keeps its
capitals too.
```

**B2. JetBrains Mono bullet (Typography).** Find:
```
- **JetBrains Mono** — numeric and code accents only, used **sparingly** (IDs like `AOT-2048`, SLAs
  like `99.98%`, deltas like `+12%`), with tabular figures.
```
Replace:
```
- **JetBrains Mono** — numeric and code accents only, used **sparingly** (IDs like `AOT-2048`, SLAs
  like `99.98%`, deltas like `+12%`), with tabular figures. Never set words in mono: eyebrows,
  labels, tags and other uppercase text use Poppins SemiBold, keeping their letter-spacing.
```

**B3. Brand shapes (Shapes, after the Iconography paragraph).** Find:
```
inlined as SVG with `stroke="currentColor"` so they inherit text colour. Never emoji.
```
Replace:
```
inlined as SVG with `stroke="currentColor"` so they inherit text colour. Never emoji.

**Brand shapes:** the triangle, circle and plus have softened corners: the triangle's points and
the plus's arm ends are rounded. Always use the official artwork (the AOT Design System's
`assets/brand/shape-triangle.svg`, `shape-circle.svg`, `shape-plus.svg` and `aot-logo-icon.svg`),
placed as images or with their path data copied exactly into an inline SVG and resized with a
`scale` transform. Never redraw them with a polygon, crossed rectangles, a CSS `clip-path` or a
border trick: those come out sharp-cornered and off-brand.
```

**B4. Do line on real assets (Do's and Don'ts).** Find:
```
- **Do** use the real logo and illustration assets instead of redrawing them.
```
Replace:
```
- **Do** use the real logo, brand shape and illustration assets instead of redrawing them.
```

**B5. Don't line on product names (Do's and Don'ts).** Find:
```
- **Don't** capitalise product names — caseflow, formsflow and m8flow are always lowercase.
```
Replace:
```
- **Don't** capitalise product names — caseflow, formsflow, m8flow, node-wire and delphi are always
  lowercase. Only the SLED360 product suite keeps its capitals.
- **Don't** set eyebrows or other words in JetBrains Mono, or redraw the brand shapes.
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect exactly the five edits above, all
   in the prose below the front matter. The plugin copy under
   `plugins/aot-design/` should show the same diff. Report anything else.

Merging publishes a new AOT release, because `DESIGN.md` changes.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- `CLAUDE.md` still tells agents to read upstream values from
  `project/tokens/colors.css`. The artifact's clean-up on 2026-12-16 moved
  token values to `project/tokens.json` (compiled to `project/tokens.css`) and
  archived the old `project/tokens/*.css` files. That fix is a separate
  `[repo]` PR.
- A product list in `DESIGN.md` (what each of the six products is): the
  artifact's README has it, but `DESIGN.md` covers naming only.
- No token values, components or front matter change.
