# Changelog

Changes to the published `DESIGN.md` files. Newest first, each entry tagged
with its system.

## 2026-12-31 [formsflow] Status colours

- New status roles for pills, alerts and validation: `critical-*` (pink),
  `warning-*` (yellow), `success-*` (green) and `error-*`, which shares
  critical's pink. Each has five slots: `surface`, `outline`, `selected`,
  `fill` and `shade` (text).
- `primary` gains `surface`, `outline`, `selected` and `fill` slots, also used
  for info messages. `primary` and `primary-hover` don't change.
- New `950` step, the darkest, on all nine hue ramps.
- New rules: never show a status by colour alone, and use `warning-fill` on
  white cards only, or with an icon and label.
- Request: `changes/2026-12-15-formsflow-status-colours.md`.

## 2026-12-30 [aot] H3 subheads in Title Case

- **Changed:** `h3` subheads are Title Case, in product UI too. They were
  Sentence case. Body and captions stay Sentence case.
- Request: `changes/2026-11-17-aot-h3-title-case.md`.

## 2026-12-29 [aot] Dark theme

- New dark theme for product UI: gunmetal cards on a darker page, with
  `dark-*` colours, shadows and components.
- New "Dark theme" section under Colors, covering how to switch it on, links,
  buttons, borders, focus, scrims, sidebars and the logo.
- The light theme doesn't change.
- Request: `changes/2026-12-29-aot-dark-theme.md`.

## 2026-12-29 [aot] Outline button border, hover and dark version

- Outline buttons use a 2px `primary-dark` border on light surfaces.
- New `button-outline-inverse` for dark surfaces, with a sky-blue border and
  white label.
- **Changed:** on hover, outline buttons fill with their border colour and the
  label inverts, instead of darkening by about 6%.
- Request: `changes/2026-11-17-aot-outlined-button.md`.

## 2026-12-29 [aot] Dark blue for accent words in headings

- New `primary-dark` colour (`#1A6E8E`), a darker sky-blue for light surfaces,
  and a `heading-accent` component that uses it.
- New rule: don't set sky-blue text on light surfaces.
- Request: `changes/2026-11-18-aot-headline-accent-blue.md`.

## 2026-12-29 [aot] Status text colours, control borders and focus ring

- New `info-text`, `success-text`, `warning-text` and `error-text` colours for
  status text and icons on light surfaces. The brand hues stay for fills and
  dots.
- **Changed:** `shadows.focus` is now a 2px gunmetal ring with a 2px white gap,
  not a translucent sky-blue ring. New `shadows.focus-inverse` for dark
  surfaces.
- Form controls use a darker `#7E878C` border.
- New soft badge components for info, success, warning and error.
- New rule: never show a status by colour alone.
- Request: `changes/2026-12-29-aot-status-text-borders-focus.md`.

## 2026-12-29 [aot] Missing spacing steps and the 12px type size

- New spacing steps, already in the AOT Design System artifact: `space-3`
  (12px), `space-5` (20px), `space-10` (40px), `space-20` (80px) and `space-24`
  (96px). `xs` to `3xl` are unchanged.
- New `text-xs` type size (12px), for dense product UI only, never for body
  text. Nothing goes smaller.
- Request: `changes/2026-12-29-aot-spacing-steps-and-12px-type.md`.

## 2026-12-17 [aot] JetBrains Mono for numbers and code only

- JetBrains Mono is now only for numbers, IDs, figures and code snippets. The
  word "accents" is gone. Words never go in mono, including eyebrows, labels,
  tags, captions, navigation and button text: use Poppins SemiBold for those.
- No token values, components or front matter change.
- Request: `changes/2026-12-17-aot-mono-numbers-code-only.md`.

## 2026-12-17 [repo] CLAUDE.md names the current upstream token files

- The AOT upstream-values line in `CLAUDE.md` now points to `project/tokens.json`
  (compiled to `project/tokens.css`). The artifact's 2026-12-16 clean-up archived
  the old `project/tokens/*.css` files it named.
- No change to either system's `DESIGN.md`, so no release.

## 2026-12-17 [aot] SLED360 naming, brand shapes and mono labels

- SLED360 is the one exception to lowercase product names. It keeps its
  capitals, as a product suite. The Don't line now names all five lowercase
  products.
- Brand shapes (triangle, circle, plus) must come from the official artwork,
  either as image files or with their path data copied exactly. Redrawing them
  gives sharp corners.
- JetBrains Mono is for numbers and data only. Eyebrows, labels and tags use
  Poppins SemiBold with their letter-spacing.
- No token values, components or front matter change.
- Request: `changes/2026-12-17-aot-sled360-shapes-eyebrows.md`.

## 2026-11-12 [aot] Upstream reference after the move to Claude

- The source comment in `DESIGN.md` and `system.json` now name the AOT Design
  System artifact in Claude (https://claude.ai/artifact/YCmVtamuUv1XR4spQE447N)
  as the source, with the old Claude Design project ID kept as history.
- No token values change.
- Request: `changes/2026-11-10-aot-upstream-reference.md`.

## 2026-11-12 [repo] AOT upstream moved to Claude

- The AOT Technologies Design System moved from standalone Claude Design to a
  Design System artifact in Claude (https://claude.ai/artifact/YCmVtamuUv1XR4spQE447N) on 2026-11-10.
- `CLAUDE.md`, the README, `/new-change`, `/apply-change` and
  `changes/TEMPLATE.md` now name the artifact as AOT's upstream. `CLAUDE.md`
  says how to check upstream values now that `/design-sync` can't reach it.
- The references inside `systems/aot/` change separately:
  `changes/2026-11-10-aot-upstream-reference.md`.

## 2026-11-12 [formsflow] Primary button states

- `button-primary` no longer has a solid `primary` fill at rest. The product
  spec follows the formsflow V8 Primary-Button: gray-50 fill, 1px indigo-500
  border, gray-800 `body-sml` text. On hover the border turns to `primary`.
- New selected (indigo-100 fill, `primary` border) and disabled (indigo-300
  border, gray-200 text) states. "Pressed" is no longer specified.
- New marketing-pages variant from the web Nav CTA: indigo-100 fill, 1px
  `primary` border, gray-800 `body` text. On hover it fills `primary` with
  `on-primary` text.
- `primary-hover` is unchanged, though no button state uses it now.
- Request: `changes/2026-11-12-formsflow-button-primary-states.md`.

## 2026-11-10 [aot] Primary button hover and shadow tokens

- New `colors.primary-hover` (`#33B9E2`, sky-blue darkened 6%), used by
  `button-primary-hover`. It matches `--color-brand-hover` in Claude Design.
- New `shadows` group: `xs`, `sm`, `md` and `lg` with the exact upstream
  values, plus `focus` for the 3px sky-blue ring. The Elevation prose now
  names these tokens instead of giving ranges.
- Motion prose: buttons darken ~6% on hover, not brighten; primary buttons use
  `{colors.primary-hover}`.
- Request: `changes/2026-10-21-aot-button-hover-and-shadows.md`.

## 2026-10-22 [repo] Claude plugins and GitHub releases

- The repo is now a Claude plugin marketplace, `aot-design-systems`, with one
  plugin per system: `formsflow-design` and `aot-design`. Each holds a skill
  and a generated copy of the system's `DESIGN.md`.
- `make build` refreshes the plugin copies (`scripts/build_plugins.py`), and a
  new `plugin-current` check in `make verify` fails if one is stale.
- `.github/workflows/release.yml` publishes a GitHub release per system when
  its `DESIGN.md` changes on `main` (`scripts/release.py`).
- README: new "Using these files" section.

## 2026-10-21 [formsflow] Email section aligned with zeroheight

- Scope no longer lists trial emails: marketing, onboarding lifecycle and
  account notifications.
- The Outlook for Windows conditional style is now given as an exact snippet.
- Added one `h1` per email, what each email size is for, and the fallback
  stack on every text element.
- Request: `changes/2026-10-21-formsflow-email-zeroheight-alignment.md`.

## 2026-10-21 [formsflow] Heading weights

- `h1`, `h2` and `h3` now default to semibold (600) instead of medium (500),
  matching zeroheight. `max1` stays medium; `max2` to `max6` are unchanged.
- Email: the weights note now explains why email avoids medium and light,
  instead of treating semibold headings as an exception.
- Request: `changes/2026-10-21-formsflow-heading-weights.md`.

## 2026-10-21 [formsflow] Line heights and email guidance

- Every size now has its own px line-height (from `16px` for `caption` to
  `88px` for `max6`) instead of `1`.
- `tokens/typography.json`: line heights only, read from the Figma text styles
  on the `formsflow-V8` branch through the Figma connector (not a plugin
  export). All other values matched Figma and are unchanged.
- Prose: a 12-size scale, per-size line heights, and a new Email section (font
  stack, semibold headings, sizes, container). Workflow notification emails
  are out of scope.
- Request: `changes/2026-10-21-formsflow-line-height-and-email.md`.

## 2026-10-21 [repo] Two-system setup

- The repo now holds two systems, each with its own `DESIGN.md`:
  `systems/formsflow/` (generated) and `systems/aot/` (manual).
- Added `systems/<name>/system.json` (mode and checks) and `scripts/verify.py`.
  `make build` and `make verify` take an optional `SYSTEM=<name>`.
- Added `.github/CODEOWNERS`: @timng-aot reviews all changes.

## 2026-10-21 [aot] Added to the repo

- Imported the existing AOT Technologies `DESIGN.md` unchanged (from the
  Claude Design project). It lints at 0 errors and 0 warnings.

## 2026-10-21 [formsflow] Pipeline rebuilt

- Rebuilt the July converter as `scripts/build_design_md.py`. It reproduces the
  July `DESIGN.md` byte for byte.
- Reconstructed `tokens/` from that `DESIGN.md` (bootstrap; see `CLAUDE.md`).
- Verify checks: build is current, prose colour ramp is in sync, and lint is
  0/0 (`@google/design.md` 0.4.0).
- No change to `DESIGN.md` content.
- Pending: `changes/2026-10-21-formsflow-line-height-and-email.md`.

## 2026-07 [formsflow] First version

- Front matter generated from the Figma exports, with semantic colour roles,
  default weight per size and the radius scale.
- Prose distilled from zeroheight: brand, voice, naming, logo, do's and don'ts.
