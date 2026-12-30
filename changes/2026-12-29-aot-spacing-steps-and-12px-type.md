# Change request: missing spacing steps and the 12px type size

- **ID:** 2026-12-29-aot-spacing-steps-and-12px-type
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-29)
- **Touches:** `systems/aot/DESIGN.md` (front matter and prose)

## Why

`DESIGN.md` leaves out values that the AOT Design System artifact in Claude
already has. Agents that only read `DESIGN.md` treat 12px spacing and 12px type
as off-system, so they either avoid them or invent their own names.

The gap came up in an audit of the node-wire playground's design tokens
(December 2026). 12px is its most-used spacing step, and it also uses 20, 40 and
96px spacing and 12px type.

### Findings from the artifact (read-only, 2026-12-29)

Read from `project/api/tokens.md`, version `1797631226-4848`:

| Upstream token | Value | In `DESIGN.md` |
| --- | --- | --- |
| `--space-3` | `12px` | Missing |
| `--space-5` | `20px` | Missing |
| `--space-10` | `40px` | Missing |
| `--space-20` | `80px` | Missing |
| `--space-24` | `96px` | Missing |
| `--text-xs` | `12px` | Missing |

- Upstream describes `--text-xs` only as "Supporting type size". It has no font
  family, weight, line height or usage rule.
- The other upstream spacing steps match `spacing.xs` to `spacing.3xl`.

## Decisions

1. **Scope** (Tim, 2026-12-29): add the 12, 20, 40, 80 and 96px spacing steps
   and the 12px type size. The playground doesn't need 80px, but adding it
   completes the scale. Leave out 11px and 13px type, which upstream doesn't
   have.
2. **New spacing steps keep their upstream names** (Tim, 2026-12-29):
   `space-3`, `space-5`, `space-10`, `space-20` and `space-24`. The existing
   names run `xs` to `3xl`, with no room between `sm` (8px) and `md` (16px), and
   they don't change. `DESIGN.md` therefore has two spacing naming styles.
3. **12px type is a size-only `text-xs` entry** (Tim, 2026-12-29), because
   upstream gives no other values. A full type role would need a weight and line
   height decided upstream first.
4. **12px type is for dense product UI only, never for body text, and nothing
   goes smaller** (Tim, 2026-12-29). Upstream had no such rule, so it was
   added there first (Part A).

## Part A: upstream change (done 2026-12-29)

No token values change: all six are already upstream.

In the AOT Design System artifact in Claude, add the 12px usage rule (Decision 4)
to the type guidance in `project/README.md`. Added by Tim, then checked read-only by Claude Code on
2026-12-29 (version `1798576021-6538`):

> `--text-xs` (12px) is a supporting size for dense product UI only, never for
> body text. It's the smallest size: don't go below it.

**Claude Code checks before going further.** Stop and report if any check fails:

- No decision above is still marked **Open**.
- In the artifact, `--space-3`, `--space-5`, `--space-10`, `--space-20`,
  `--space-24` and `--text-xs` still have the values in the table above.
- The 12px usage rule is in the artifact.

## Part B: source edits (`systems/aot/DESIGN.md`)

Each find string must match exactly once.

**B1. Spacing steps.** Find:
```
  3xl: 64px
```
Replace:
```
  3xl: 64px
  space-3: 12px             # in-between steps keep their upstream names
  space-5: 20px
  space-10: 40px
  space-20: 80px
  space-24: 96px
```

**B2. 12px type size.** Find:
```
    letterSpacing: 0.06em
```
Replace:
```
    letterSpacing: 0.06em
  text-xs:
    fontSize: 0.75rem         # 12px — supporting size, not a full role
```

**B3. Layout prose.** Find:
```
Spacing follows an **8-point grid** (`spacing.xs` 4px → `spacing.3xl` 64px). Layouts breathe: default
```
Replace:
```
Spacing follows an **8-point grid** (`spacing.xs` → `spacing.3xl`). Use the `spacing.space-*` steps
when a layout needs a size between or beyond those. Layouts breathe: default
```

**B4. Typography prose.** Find:
```
  (write source labels in sentence case, e.g. `New case`).
```
Replace:
```
  (write source labels in sentence case, e.g. `New case`). `text-xs` is a supporting size for dense
  product UI only, never for body text. It's the smallest size: don't go below it.
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy of `DESIGN.md`).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect exactly:
   - five added spacing steps (B1);
   - one added `text-xs` size (B2);
   - the Layout and Typography prose edits (B3, B4).

   Report anything else. The plugin copy under `plugins/aot-design/` should show
   the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- 11px and 13px type (Decision 1).
- Renaming `xs` to `3xl` to match upstream (Decision 2).
- Status colours for text and icons, a form control border and the focus ring:
  a separate request that changes upstream first.
- A dark theme.
- Changes to the node-wire playground.
- formsflow.ai: a separate system, not affected.
