# Change request: amber accent words in headings on light backgrounds

- **ID:** 2026-12-30-aot-headline-accent-amber
- **System:** aot
- **Requested by:** Tim
- **Status:** draft
- **Touches:** `systems/aot/DESIGN.md` (Colors prose; Do's and Don'ts; option C
  also adds a colour and a component)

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

**Format constraints.** `make verify` fails on any linter warning. A colour
that no component references gets an `orphaned-tokens` warning, and component
contrast is checked at 4.5:1 whatever the type size. So a new colour token needs
a component that uses it, and at least 4.5:1 on that component's background.

## Decisions

1. **Open: what should replace amber for accent words on light backgrounds?**

   | Option | Value | White | `#F9F9F9` | `#ECEDEF` | Trade-off |
   | --- | --- | --- | --- | --- | --- |
   | Today | `#ECB22E` | 1.91:1 | 1.82:1 | 1.63:1 | Fails everywhere |
   | **A. Dark blue** | `primary-dark` `#1A6E8E` | 5.73:1 | 5.44:1 | 4.89:1 | No new colour. Headings lose the amber accent, and "Enterprise applications" becomes all blue. |
   | **B. Gunmetal** | `text-primary` `#2C373C` | 12.22:1 | 11.60:1 | 10.43:1 | No new colour. The word is no longer an accent. |
   | **C. Dark amber** | `#805D00`, as its own token | 6.03:1 | 5.73:1 | 5.15:1 | Keeps a second accent, but it reads as brown and matches warning text. |
   | **D. A new amber** | To be specified | | | | Needs a value from the brand owner, and at least 4.5:1 to be a token. |

2. **Open: can accent words in headings be amber on dark surfaces?** Amber
   passes on gunmetal, but `DESIGN.md` only names sky-blue there.
3. **Open, option C only: the token names.** This draft uses `amber-dark` here
   and `color-amber-dark` upstream, to match `primary-dark` and
   `color-brand-dark`.

## Part A: upstream change (a person does this first)

In the AOT Design System artifact in Claude, `project/README.md`, Visual
foundations → Colour, replace this text:

> Sky-blue is too light for text on light surfaces. For accent words in
> headings there, use the darker `--color-brand-dark`.

| Option | New text |
| --- | --- |
| A | Sky-blue and amber are too light for text on light surfaces. For accent words in headings there, use the darker `--color-brand-dark`. |
| B | Sky-blue and amber are too light for text on light surfaces. For accent words in headings there, use the darker `--color-brand-dark` in place of sky-blue. Don't use an amber accent. |
| C | Sky-blue and amber are too light for text on light surfaces. For accent words in headings there, use the darker `--color-brand-dark` or `--color-amber-dark`. |

**Option C only.** Also add a colour to `project/tokens.json`:

| Item | Value |
| --- | --- |
| Name | `color-amber-dark` |
| Light | `#805D00` |
| Dark | `{aot-yellow-red}` if decision 2 is yes. If it's no, settle this value first. |
| Usage note | "Darker amber for light surfaces: accent words in headings." |

**Option D.** Replace this part once the value is specified.

**Claude Code checks before going further.** Stop and report if the upstream
text or value doesn't match the chosen option.

## Part B: source edits (`systems/aot/DESIGN.md`)

Apply only the chosen option's edits, and delete the others from this request
once decision 1 is made. Each find string matches exactly once (checked
2026-12-30).

**B1. Colors prose (all options).** Find:
```
Sky-blue is too light for text on light surfaces. For accent words in headings there, use the darker
`{colors.primary-dark}`; on dark surfaces, use `{colors.primary}`.
```
Replace, option A:
```
Sky-blue and amber are too light for text on light surfaces. For accent words in headings there, use
the darker `{colors.primary-dark}`; on dark surfaces, use `{colors.primary}`.
```
Replace, option B:
```
Sky-blue and amber are too light for text on light surfaces. For accent words in headings there, use
the darker `{colors.primary-dark}` in place of sky-blue, and don't use an amber accent. On dark
surfaces, use `{colors.primary}`.
```
Replace, option C:
```
Sky-blue and amber are too light for text on light surfaces. For accent words in headings there, use
the darker `{colors.primary-dark}` or `{colors.amber-dark}`; on dark surfaces, use `{colors.primary}`.
```
If decision 2 is yes, end the chosen text with "use `{colors.primary}` or
`{colors.amber}`."

**B2. Do's and Don'ts (all options).** Find:
```
- **Don't** set sky-blue text on light surfaces. Use `{colors.primary-dark}` for heading accents.
```
Replace, options A and B:
```
- **Don't** set sky-blue or amber text on light surfaces. Use `{colors.primary-dark}` for heading
  accents.
```
Replace, option C:
```
- **Don't** set sky-blue or amber text on light surfaces. Use `{colors.primary-dark}` or
  `{colors.amber-dark}` for heading accents.
```

**B3. Colour token (option C only).** Find:
```
  amber: "#ECB22E"            # yellow-red — the plus
```
Replace:
```
  amber: "#ECB22E"            # yellow-red — the plus
  amber-dark: "#805D00"       # darker amber for light surfaces — heading accents
```

**B4. Heading accent component (option C only).** Find:
```
    textColor: "{colors.primary-dark}"
    typography: "{typography.h1}"
```
Replace:
```
    textColor: "{colors.primary-dark}"
    typography: "{typography.h1}"
  heading-accent-amber:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.amber-dark}"
    typography: "{typography.h1}"
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes only the plugin copy).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect exactly: B1 and B2, plus B3 and B4
   for option C. Report anything else. The plugin copy under
   `plugins/aot-design/` should show the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- Any change to the website. The web developer recolours the four words once
  this is decided.
- Sky-blue accent words, settled in `2026-11-18-aot-headline-accent-blue`.
- Raspberry accent words. Raspberry passes at heading sizes on white (4.66:1).
- Amber fills, status dots and the plus shape, and the amber "+" symbols on the
  website.
- formsflow.ai: a separate system with its own colours. Not affected.
