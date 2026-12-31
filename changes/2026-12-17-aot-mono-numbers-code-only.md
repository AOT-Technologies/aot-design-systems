# Change request: JetBrains Mono for numbers and code only

- **ID:** 2026-12-17-aot-mono-numbers-code-only
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-17)
- **Touches:** `systems/aot/DESIGN.md` (prose only)

## Why

`DESIGN.md` still calls JetBrains Mono "numeric and code accents". "Accents"
reads as permission to set short words in mono, and generated work keeps doing
it: eyebrows, labels and tags in mono. The earlier request
(`changes/2026-12-17-aot-sled360-shapes-eyebrows.md`) named eyebrows, labels
and tags, but not captions, navigation or button text, and kept the word
"accents".

Upstream, the AOT Technologies Design System artifact in Claude
(https://claude.ai/artifact/YCmVtamuUv1XR4spQE447N) tightened the rule on
2026-12-17. Its README (Content fundamentals, Numbers & data) now says
JetBrains Mono is only for numbers, IDs, figures and code snippets. It lists
the text that must not be set in mono and says to use Poppins SemiBold for it.

## Decisions

1. **JetBrains Mono is only for numbers, IDs, figures and code snippets.**
   Words never go in mono. That includes eyebrows, labels, tags, captions,
   navigation and button text, which use Poppins SemiBold and keep any
   uppercase and letter-spacing. Made by Tim on 2026-12-17.

## Part A: upstream change

Not needed: the rule is already in the artifact's README, and its
`components/bundle.css` carries the same note on the `.aot-mono` helper. No
token values change.

## Part B: source edits

All in `systems/aot/DESIGN.md`. Each find string must match exactly once.

**B1. JetBrains Mono bullet (Typography).** Find:
```
- **JetBrains Mono** — numeric and code accents only, used **sparingly** (IDs like `AOT-2048`, SLAs
  like `99.98%`, deltas like `+12%`), with tabular figures. Never set words in mono: eyebrows,
  labels, tags and other uppercase text use Poppins SemiBold, keeping their letter-spacing.
```
Replace:
```
- **JetBrains Mono** — numbers, IDs, figures and code snippets only, used **sparingly** (IDs like
  `AOT-2048`, SLAs like `99.98%`, deltas like `+12%`), with tabular figures. Never set words in
  mono, including eyebrows, labels, tags, captions, navigation and button text: use Poppins
  SemiBold for those, keeping any uppercase and letter-spacing.
```

**B2. Don't line (Do's and Don'ts).** Find:
```
- **Don't** set eyebrows or other words in JetBrains Mono, or redraw the brand shapes.
```
Replace:
```
- **Don't** set words in JetBrains Mono (eyebrows, labels, tags, captions, navigation or button
  text), or redraw the brand shapes.
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect exactly the two edits above, both
   in the prose below the front matter. The plugin copy under
   `plugins/aot-design/` should show the same diff. Report anything else.

Merging publishes a new AOT release, because `DESIGN.md` changes.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- No token values, components or front matter change.
- The formsflow.ai system: its type rules are its own.
