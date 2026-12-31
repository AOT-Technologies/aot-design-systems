# Change request: amber accent words in headings on light backgrounds

- **ID:** 2026-12-30-aot-headline-accent-amber
- **System:** aot
- **Requested by:** Tim
- **Status:** pending
- **Touches:** `systems/aot/DESIGN.md` (Colors prose; Do's and Don'ts)

## Why

AOT headings sometimes set a word in amber as a brand accent. On light
backgrounds, amber `#ECB22E` (`colors.amber`) fails contrast as text, even at
heading sizes. `DESIGN.md` doesn't say what to use instead.

**Where this came from.** The November 2026 website audit measured coloured
text on aot-technologies.com at 1440px on 16 November 2026. This is finding
F-35, split from F-29 on 30 December. Four accent words are amber on white, all
56px, at 1.91:1:

| Page | Amber words | Other accent colours measured in the audit |
| --- | --- | --- |
| Education | "learning" | Sky-blue |
| Enterprise Applications | "applications" | Sky-blue ("Enterprise") |
| Finance and Banking | "Regulated Financial" | Raspberry ("modular", on gunmetal) |
| Government Services | "Effectively" | Sky-blue |

On 30 December, the Education and Government Services words were still amber on
the live site. In both headings, another accent word is raspberry ("teaching"
and "Swiftly"). The other two pages weren't re-checked.

WCAG 2.2 SC 1.4.3 needs 3:1 for large text (24px or more, or 18.66px or more in
bold) and 4.5:1 for smaller text. Amber passes on gunmetal (6.38:1), so dark
backgrounds aren't affected.

**What the brand sources say:**

- The 2025 style guide (p.22): "Reserve the use of accent colours only for
  larger headline typography." Accent words in headings are intended.
- `DESIGN.md` and the AOT Design System artifact (read 2026-12-30) say sky-blue
  is too light for text on light surfaces and give a darker blue for heading
  accents. Neither mentions amber.
- The other brand yellows don't help. Orange `#FFA100` (2.03:1 on white) and
  yellow-crayola `#FFD57E` (1.39:1) both fail, and both are for illustrations
  only.
- `warning-text` `#805D00` is already a dark amber: its hue (44°) is almost the
  same as amber's (42°).

## Decisions

1. **Use the existing dark blue, `primary-dark` `#1A6E8E`, for accent words on
   light backgrounds, in place of amber** (Tim, 2026-12-30). It needs no new
   colour. "Enterprise applications" becomes all blue. Raspberry accents don't
   change.

   | Option | Value | White | `#F9F9F9` | `#ECEDEF` |
   | --- | --- | --- | --- | --- |
   | Today | `#ECB22E` | 1.91:1 | 1.82:1 | 1.63:1 |
   | **Chosen: dark blue** | `#1A6E8E` | 5.73:1 | 5.44:1 | 4.89:1 |
   | Gunmetal | `#2C373C` | 12.22:1 | 11.60:1 | 10.43:1 |
   | Dark amber | `#805D00` | 6.03:1 | 5.73:1 | 5.15:1 |

2. **Accent words in headings can be amber on dark surfaces**, as well as
   sky-blue (Tim, 2026-12-30). Amber passes on gunmetal (6.38:1). This
   request leaves the product UI dark theme's existing rule (sky-blue) as it is.

## Part A: upstream change (a person does this first)

In the AOT Design System artifact in Claude, `project/README.md`, Visual
foundations → Colour, replace this text:

> Sky-blue is too light for text on light surfaces. For accent words in
> headings there, use the darker `--color-brand-dark`.

With:

> Sky-blue and amber are too light for text on light surfaces. For accent words
> in headings there, use the darker `--color-brand-dark`. On dark surfaces, use
> `--color-brand` or `--aot-yellow-red`.

No token values change.

**Claude Code checks before going further.** Stop and report if the upstream
text doesn't match.

## Part B: source edits (`systems/aot/DESIGN.md`)

Each find string matches exactly once (checked 2026-12-30).

**B1. Colors prose.** Find:
```
Sky-blue is too light for text on light surfaces. For accent words in headings there, use the darker
`{colors.primary-dark}`; on dark surfaces, use `{colors.primary}`.
```
Replace:
```
Sky-blue and amber are too light for text on light surfaces. For accent words in headings there, use
the darker `{colors.primary-dark}`; on dark surfaces, use `{colors.primary}` or `{colors.amber}`.
```

**B2. Do's and Don'ts.** Find:
```
- **Don't** set sky-blue text on light surfaces. Use `{colors.primary-dark}` for heading accents.
```
Replace:
```
- **Don't** set sky-blue or amber text on light surfaces. Use `{colors.primary-dark}` for heading
  accents.
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes only the plugin copy).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect exactly: B1 and B2.
   Report anything else. The plugin copy under
   `plugins/aot-design/` should show the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- The dark theme rules for product UI. Accent words there stay sky-blue.
- Any change to the website. The web developer recolours the four words
  separately.
- Sky-blue accent words, settled in `2026-11-18-aot-headline-accent-blue`.
- Raspberry accent words. Raspberry passes at heading sizes on white (4.66:1).
- Amber fills, status dots and the plus shape, and the amber "+" symbols on the
  website.
- formsflow.ai: a separate system with its own colours. Not affected.
