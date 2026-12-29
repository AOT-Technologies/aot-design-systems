# Change request: a blue for accent words in headlines

- **ID:** 2026-11-18-aot-headline-accent-blue
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-29)
- **Touches:** `systems/aot/DESIGN.md` (new colour `primary-dark` and
  component `heading-accent`; Colors prose; Do's and Don'ts)

## Why

AOT headlines often set one or two words in sky-blue as a brand accent. On
light backgrounds, sky-blue `#36C5F0` (`colors.primary`) fails contrast as
text, even at headline sizes. The brand wants to keep a blue accent, so it
needs a blue that passes.

**Where this came from.** The November 2026 website audit (finding F-29)
measured coloured text on aot-technologies.com at 1440px on 16 November 2026.
Sky-blue accent words fail on every light background the site uses:

| Background | Sky-blue contrast | Where |
| --- | --- | --- |
| White `#FFFFFF` | 2.02:1 | 34 headline words (48–64px) on 11 pages, including Home |
| `#F9F9F9` | 1.92:1 | 9 headline words (36–64px) on delphi, Cloud Readiness for AI and Healthcare |
| Light grey `#ECEDEF` (`surface-muted`) | 1.72:1 | "platform" (64px) on m8flow |

WCAG 2.2 SC 1.4.3 needs 3:1 for large text (24px or more, or 18.66px or more
in bold) and 4.5:1 for smaller text. These words are all large, so 3:1 is
the minimum. Sky-blue passes on gunmetal (6.05:1), so dark backgrounds aren't
affected.

**What the brand sources say:**

- The 2025 style guide (p.22): "Reserve the use of accent colours only for
  larger headline typography." Accent words in headlines are intended.
- The style guide (p.20) and `DESIGN.md` Colors: the complementary palette,
  including blue-ncs `#2F8AB7`, is "reserved for brand illustrations only".
  `DESIGN.md` deliberately doesn't expose it as a colour token.
- Upstream `project/tokens/colors.css` (read 2026-11-17) already uses
  blue-ncs in UI: `--text-link` and `--status-info`. `DESIGN.md` also uses it
  for the info status colour.
- Neither `DESIGN.md` nor upstream says which colour to use for accent words
  on light backgrounds.

**Format constraints.** These were checked on throwaway copies of `DESIGN.md`
with the pinned linter (`@google/design.md` 0.4.0). `make verify` treats any
warning as a failure.

- A colour token that no component references gets an `orphaned-tokens`
  warning.
- A component's `contrast-ratio` check applies the 4.5:1 minimum whatever the
  typography size. A heading component with `typography.h1` still fails at
  3.86:1 (`#2F8AB7`) and 3.55:1 (`#0E93BB`).

So a blue that only reaches 3:1 can be recorded in the prose, but not as a
front-matter token. A front-matter token needs at least 4.5:1 on each light
background it's used on.

**What changed on 2026-12-29.** Request
`2026-12-29-aot-status-text-borders-focus` added `#1A6E8E` as `info-text`. Its
hue (197°) is almost the same as sky-blue's (194°), and it passes 4.5:1 on
every light AOT surface. So the accent no longer needs a new colour value, an
exception to the illustration-only rule, or a prose-only record.

## Decisions

All made by Tim.

1. **Keep a blue accent for headline words on light backgrounds**, rather than
   switching them to gunmetal (2026-11-18).
2. **The blue is `#1A6E8E`** (2026-12-29).

   | Option | Value | White | `#F9F9F9` | `#ECEDEF` |
   | --- | --- | --- | --- | --- |
   | **Chosen: AOT's dark blue** | `#1A6E8E` | 5.73:1 | 5.44:1 | 4.89:1 |
   | Complementary blue | `#2F8AB7` | 3.86:1 | 3.67:1 | 3.30:1 |
   | New darker sky-blue | `#0E93BB` | 3.55:1 | 3.38:1 | 3.03:1 |

3. **Record it as its own colour token**, separate from `info-text`, so that
   changing one doesn't change the other (2026-12-29). The name is
   `primary-dark`: the darker partner of `primary`, for light surfaces.
   `accent-text` was considered, but `accent` is already sea-green.
4. **No exception to the illustration-only rule.** The complementary blue isn't
   used.

Request `2026-11-17-aot-outlined-button` also uses `primary-dark`, so apply this
request first.

## Part A: upstream change (done 2026-12-29)

Made in the AOT Design System artifact by Tim, then checked read-only by
Claude Code (version `1798585038-f7fd`).

In the AOT Design System artifact in Claude:

| Item | Value |
| --- | --- |
| `project/tokens.json`: new colour `color-brand-dark` | `#1A6E8E` |
| Its usage note | "Darker sky-blue for light surfaces: accent words in headings. Use color-brand on dark surfaces." |

- `project/README.md`, Visual foundations → Colour, add: "Sky-blue is too light
  for text on light surfaces. For accent words in headings there, use the darker
  `--color-brand-dark`."

`DESIGN.md` calls this colour `primary-dark`, as it already calls
`color-brand` `primary`.

**Claude Code checks before going further.** Stop and report if the value,
usage note or README line doesn't match.

## Part B: source edits (`systems/aot/DESIGN.md`)

Each find string matches exactly once (checked 2026-12-29).

**B1. Colour token.** Find:
```
  primary-hover: "#33B9E2"    # sky-blue darkened 6% — primary button hover
```
Replace:
```
  primary-hover: "#33B9E2"    # sky-blue darkened 6% — primary button hover
  primary-dark: "#1A6E8E"     # darker sky-blue for light surfaces — heading accents
```

**B2. Heading accent component.** Find:
```
components:
  button-primary:
```
Replace:
```
components:
  heading-accent:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-dark}"
    typography: "{typography.h1}"
  button-primary:
```

**B3. Colors prose.** Find:
```
only — never for UI chrome**, so it is intentionally not exposed as UI tokens above.
```
Replace:
```
only — never for UI chrome**, so it is intentionally not exposed as UI tokens above.

Sky-blue is too light for text on light surfaces. For accent words in headings there, use the darker
`{colors.primary-dark}`; on dark surfaces, use `{colors.primary}`.
```

**B4. Do's and Don'ts.** Find:
```
- **Don't** use the complementary palette for UI chrome — it is for brand illustrations only.
```
Replace:
```
- **Don't** use the complementary palette for UI chrome — it is for brand illustrations only.
- **Don't** set sky-blue text on light surfaces. Use `{colors.primary-dark}` for heading accents.
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy of `DESIGN.md`).
2. `make verify`: every check passes for every system. In particular, no
   `orphaned-tokens` or `contrast-ratio` warnings.
3. `git diff systems/aot/DESIGN.md`. Expect exactly: the B1 to B4 edits. Report anything else. The plugin copy under
   `plugins/aot-design/` should show the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- Any change to the website.
- Amber accent words on light backgrounds. No existing yellow passes, and
  that's a separate decision.
- Sky-blue on dark backgrounds, which passes.
- Link text, which has its own colour.
- Changing the linter or `make verify` to apply 3:1 to large text.
- formsflow.ai: a separate system with its own colours. Not affected.
