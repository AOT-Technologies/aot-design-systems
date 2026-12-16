# Change request: a caseflow system derived from formsflow

- **ID:** 2026-12-15-caseflow-derived-system
- **System:** caseflow (new)
- **Requested by:** Tim
- **Status:** pending (merge after caseflow's style-audit changes, D232 to D237, merge)
- **Touches:** `systems/caseflow/` (new), `plugins/caseflow-design/` (new), `.claude-plugin/marketplace.json`, `scripts/build_plugins.py`, `scripts/verify.py`, `README.md`, `CLAUDE.md`, `CHANGELOG.md`

## Why

caseflow is built on formsflow and follows formsflow's tokens wherever they
exist. Where formsflow has nothing, or where caseflow deliberately differs, it
needs values of its own. Today those live only in caseflow's theme file and
its decision log, so an agent building caseflow UI from the formsflow
`DESIGN.md` gets them wrong.

A derived system records only what caseflow adds to or overrides in
formsflow. An agent loads formsflow's `DESIGN.md` first, then caseflow's.
Nothing from formsflow is copied: caseflow's file refers to formsflow's
primitives by name.

## What it holds

Extensions (formsflow has none):

- Dark mode: surfaces, text, primary, link, status and chart colours.
- Status colours not yet in formsflow: success and info, and the warning and
  success text steps (until the formsflow status-colour request lands, then
  only what that request leaves out).
- Lifecycle tones (intake, active, waiting, execution, exception, done): rules
  only, since they point at status and primary colours.
- Stamps (late, soon).
- Chart palette: eight categorical colours per mode, the sequential ageing
  scale and "Other".
- Monospace face: JetBrains Mono.

Deliberate overrides (formsflow has a value; caseflow keeps its own):

- Tinted greys: text, muted text, borders, page and secondary surfaces.
- Shadows: one-layer elevation and inset accent stripes.
- Dialog radius: 8 px (formsflow's next step above `md` is `pill`).
- Primary hover.
- Buttons: the 5 px control radius rather than `pill`, and a solid primary
  fill on main actions rather than formsflow's outline.

Each item stat## Decisions

All by Tim, 2026-12-15 unless dated otherwise.

1. caseflow's extensions are documented in a system derived from formsflow,
   in this repo, not in formsflow and not only in caseflow's repo.
2. Dark mode is a caseflow extension, not a formsflow change, for now
   (2026-12-09).
3. The overrides above are deliberate: greys and shadows (confirmed
   2026-12-15) and the button style.
4. **Mode:** `manual`, like AOT. caseflow's default theme file is upstream;
   a value changes there first and is mirrored here by change request.
5. **Base:** `"base": "formsflow"` in `system.json`, plus a first line in
   `DESIGN.md` telling agents to load formsflow's file first. A role that is
   a formsflow primitive carries a `# = formsflow <name>` comment, and a new
   `base-refs` check verifies each one against formsflow's export.
6. **Dark mode in the front matter:** `dark-` roles in the same `colors`
   list (and `dark-` shadows), with the rules in the prose.
7. **Plugin:** `caseflow-design` carries both files. `make build` writes
   `formsflow.md` beside caseflow's `DESIGN.md`, and `plugin-current` checks
   both. The skill reads formsflow's file, then caseflow's.
8. **Timing:** the PR opens now with the values from caseflow's open
   style-audit changes (D232 to D237) and merges only after they merge.
   Merging to `main` publishes a `caseflow/` release, so it must not merge
   first.
9. **Public:** `caseflow` is published as an AOT product. The file covers the
   default theme only: no tenant themes, solution packs or client statuses.
10. **First version:** everything listed in "What it holds". When formsflow
    takes on a role caseflow extends (for example status colours), it is
    removed here in the same change.

## Part A: upstream change

None here. The values come from caseflow's default theme with its six
style-audit changes applied. Before merging, check every value in
`systems/caseflow/DESIGN.md` against the merged theme file; if any change
landed differently, update this file first.

## Part B: source edits

1. New `systems/caseflow/system.json` and `systems/caseflow/DESIGN.md`.
2. `scripts/build_plugins.py`: a system with a `base` also gets
   `<base>.md` in its plugin skill.
3. `scripts/verify.py`: `plugin-current` also checks the base copy; new
   `base-refs` check.
4. New `plugins/caseflow-design/` (`plugin.json`, `SKILL.md`) and its
   marketplace entry.
5. README and `CLAUDE.md` rows and rules for a derived system.

## Part C: build and verify

1. `make build`.
2. `make verify`: every check passes for every system.
3. `git diff`: formsflow's and AOT's `DESIGN.md` and plugin copies don't
   change.

## Part D: record

1. `CHANGELOG.md` entries tagged `[caseflow]` and `[repo]`.
2. Set **Status** to `applied` with the date when the PR merges.

 date.
3. Summarise and wait for approval, then open a PR.

## Out of scope

- Anything formsflow takes on later (for example its own status colours or
  dark mode). When it does, the matching caseflow extension is removed.
- Customer or tenant themes. Those stay in caseflow's theme engine.
