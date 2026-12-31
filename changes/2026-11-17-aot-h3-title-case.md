# Change request: H3 subheads in Title Case

- **ID:** 2026-11-17-aot-h3-title-case
- **System:** aot
- **Requested by:** Tim
- **Status:** applied (2026-12-30)
- **Touches:** `systems/aot/DESIGN.md` (Typography prose only; no token values)

## Why

`DESIGN.md` says subheads (`h3`) are Sentence case. The 2025 brand style
guide says H3 is Title Case, so agents following `DESIGN.md` write H3s that
are off-brand.

**What the style guide says** (`AOT.Technologies.Style.Guide.2025`, read
2026-11-17):

| Page | H3 |
| --- | --- |
| p.28, Typography Hierarchy Matrix | "H3 - Subsections: Poppins, Title Case, Medium, 28px" |
| p.29, Website Font Usage (homepage) | "H3 - Subsection: Poppins Title Case Medium" |
| p.30, Website Font Usage (blog or service page) | Not shown |

Every example of H3 in the guide is Title Case. The guide doesn't say which
small words stay lower case, and its own type samples aren't consistent
("Areas of Expertise", "Meets The Needs of Your Business").

**Upstream disagrees with itself.** In the AOT Design System artifact in Claude
(read 2026-12-30, version `1798587888-5eb7`):

- `project/tokens.json` describes the `h3` style as "Subsection. Poppins Medium
  28, Title Case", with a Title Case sample. This matches the guide.
- `project/README.md`, Content fundamentals → Casing, says "Subheads, body,
  captions: **Sentence case**." `DESIGN.md` says the same.

**Where this came from.** The November 2026 website audit (finding F-07) found
heading case mixed across aot-technologies.com, for example "Build Intelligent
Operations" next to "Turn form submissions into intelligent workflows". The audit
logged the conflict between `DESIGN.md` and the guide as an open question, and
this request settles it for H3.

`DESIGN.md` is also used for product UI (for example, the caseflow console
kit), so the rule reaches beyond the website (see Decision 2).

## Decisions

1. **H3 follows the style guide: Title Case.** Made by Tim on 2026-11-17.
2. **Title Case applies to every `h3`, including product UI.** Made by Tim on
   2026-12-30. The guide's type table covers "Digital & Web Interface" generally.
   Limiting it to website and marketing pages was considered, but it would need a
   second rule that the guide doesn't have.

H1 case (Title Case in the guide's type table, uppercase on its website
pages) is a separate open question from the audit and isn't part of
this request.

## Part A: upstream change (done 2026-12-30)

Made in the AOT Design System artifact by Tim, then checked read-only by
Claude Code (version `1798649471-40f2`).

In the AOT Design System artifact in Claude:

- `project/README.md`, Content fundamentals → Casing. Replace the first two
  casing lines with:
  `- Headings (H1/H2: display, Aron) and subheads (H3: Poppins): **Title Case**.`
  and `- Body, captions: **Sentence case**.`
- `project/tokens.json`: no change. It already says Title Case for `h3`.

No token values change.

**Claude Code checks before going further.** Stop and report if any check
fails:

- Upstream `README.md` no longer lists subheads as Sentence case.
- Upstream `tokens.json` still describes `h3` as Title Case.

## Part B: source edits (`systems/aot/DESIGN.md`)

The find string must match exactly once.

**B1. Typography prose.** Find:
```
the digital-first default. Subheads,
  body and captions are Sentence case; buttons
```
Replace:
```
the digital-first default. Subheads
  (`h3`) are Title Case, in product UI too. Body and captions are Sentence case; buttons
```

## Part C: build and verify

1. `make build SYSTEM=aot` (refreshes the plugin copy of `DESIGN.md`).
2. `make verify`: every check passes for every system.
3. `git diff systems/aot/DESIGN.md`. Expect exactly: the Typography prose
   edit in B1. Report anything else. The plugin copy under
   `plugins/aot-design/` should show the same diff.

## Part D: record

1. Add an entry to `CHANGELOG.md`, tagged `[aot]`.
2. Set **Status** to `applied` with the date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- H1 and H2 case. `DESIGN.md` already says Title Case for both. Whether the
  website's H1 should be uppercase (style guide pp.29–30) is still an open
  question.
- A rule for which small words stay lower case in Title Case. Neither the
  guide nor `DESIGN.md` defines one.
- Full stops at the end of headings. The guide has no rule.
- The sample caseflow screens in the artifact, which still use sentence case for
  subheads ("Recent cases").
- Fixing the website's headings (F-07). That follows once the case rules are
  settled.
- formsflow.ai: a separate system that uses sentence case throughout. Not
  affected.
