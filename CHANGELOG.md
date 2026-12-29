# Changelog

Every release of the `grounded` plugin. The version matches `version` in `.claude-plugin/plugin.json`.

## 0.4.0

- New skill `showcase-ui`: films a real UI component, pattern or screen as a short presentation video. Four actions: `storyboard` (capture the running component, write the film, read it as stills and in a browser), `render` (4K MP4 with its sound track), `sound` (new cues, timbre or level on the same picture) and `check` (the film's rules, the video's streams, a scan for broken frames, each cue found at its time).
  - The grammar is written as rules with numbers: held shots joined by cuts, one tilted angle drawn without perspective, a drifting camera, a depth of field that follows what the user acts on, black and white on a white or a black ground, the component's own motion, one sound per user action. The engine checks the measurable ones and blocks a render on an error.
  - The capture copies the running component in each state of the story: markup, source stylesheets in cascade order, fonts and images, and what the markup alone does not say (field values, hover and focus, scroll positions, canvas pixels). What it cannot carry is printed.
  - An engine and a kit of interactions run inside the film page: typing, key presses, taps, a highlight that slides, lists that filter and reorder, captured states applied to live elements, scrolling. A film is one `film.js`, a pure function of time, so the browser, the stills and every render worker draw the same frame.
  - Scripts in Node: `capture`, `build`, `stills`, `render` (parallel browsers, a repair pass for frames captured before they finished drawing, encode), `sound` (offline synthesis, peak at -8 dBFS) and `check`. Prerequisites: Node 18, Playwright with Chromium, FFmpeg.
  - Interaction sounds by ruido 0.2.4, vendored under its MIT license with an update script. `CREDITS.md` names its authors and the projects it builds on.
  - A complete example, `examples/command-menu`, with its page, capture plan and film.
- `AGENTS.md`: Node scripts are allowed where a skill ships an engine; vendored code has a place, a license, a version and an update script; a skill that vendors carries a `CREDITS.md`; a skill may ship `examples/`. The writing checks skip vendored code and license files, and `node --check` runs on every `.mjs`.

## 0.3.0

- The repository becomes a collection: the root README is an index, one line per skill, and introduces the collection's scope (design systems, interfaces, motion, agent workflows).
- `grounded-design-system` gets its own `README.md` with its actions and how to install it alone.
- Naming: the `grounded-` prefix is for skills that make an area answer; tools run by hand keep a short name.
- Plugin and marketplace descriptions follow the collection; homepage points to noechague.com/skills.

## 0.2.0

Fixes from audits run on three public repositories: a Next.js app with Tailwind v3 and shadcn/ui installed by hand, a React component library on emotion with a JS theme object and Storybook, and a Sass framework that commits its compiled CSS.

- `grounded-design-system`
  - Audit scopes first: app, library that is the design system, or both; contributor agents, consumer agents, or both; where their agent files must live. A library's consumer guidance must ship in the package. Stops and asks on an archived repository.
  - Scoring vocabulary completed: `answered`, `missing`, `disconnected`, `stale`, `violated`, `not determined`. An area with nothing to evaluate is `missing`, never answered by default. Enforcement areas are scored on their mechanism.
  - Maturity levels gain `silent` below `guesses`. The overall line is a distribution per level and per question, not a grade. Ranking uses two stated scales (frequency, cost) and says it is a judgment.
  - New area 15, consistency: one intent written several ways, raw elements beside components, semantic tokens beside palette steps, repeated class strings.
  - The area table carries the `setup` phase of each area, so `audit` maps gaps without loading `setup.md`.
  - Team decisions removed from the skill: the issue label and the exception comment prefix are now `<gap-label>` and `<exception-marker>` placeholders. `gap` reads or asks for the label (`gh label list`) and never creates one.
  - No theme is assumed: DESIGN.md, the contract test, visual regression and the audit work on each theme the system defines.
  - Scripts: shared file universe in `scripts/lib.sh` (build output, compiled CSS beside its Sass source, svgr output and files marked generated are excluded everywhere). `detect-stack.sh` reports repository kind and what a package ships, archived notices, repository access and branch protection, Tailwind v3 or v4, shadcn/ui without `components.json`, CSS-in-JS by import (re-exports included), token sources in CSS, Sass, Less, JS theme objects, Tailwind config and JSON, theme selectors, lint plugins and design rules, Husky 4, lint-staged and lefthook, CI files and gates case-insensitively, and counts Sass and Less as UI code. `count-hardcoded.sh` no longer drops adjacent matches, strips comments and code fences, separates token-source definitions and local definitions from usage, counts named colors, `bg-white`/`text-black` and `rem`, ignores runtime variables of primitive libraries and keyword arbitrary values, shows Tailwind columns only with Tailwind, lists repeated values and files rendered outside the DOM. New `component-usage.sh`: importers per component, raw elements, repeated class strings, files mixing semantic utilities with palette steps.
  - New stack references: `css-in-js.md` and `sass.md`. `tailwind-shadcn.md` covers v3 and shadcn/ui without `components.json`; `css-only.md` describes the existing token layer instead of prescribing one; `storybook.md` reads what Storybook already gives.
- New plugin command `/readiness-check`: runs the readiness test of `grounded-design-system`.

## 0.1.0

- `grounded-design-system`: first release, companion of the article "Make your design system AI-ready".
  - Actions: `audit` (read-only, scores 14 areas as answered, missing, disconnected or stale), `setup week1|week2|week3` (one phase per run, approval between phases), `gap` (issue plus gap index line, never a workaround), `test` (readiness test with a fresh agent).
  - References: doctrine, agent files, catalog, tokens, enforcement, change types, readiness tests, and seven stack mappings (Tailwind and shadcn/ui, Radix, Base UI, Storybook, Figma variables, Style Dictionary, CSS only).
  - Templates: AGENTS.md, DESIGN.md, component metadata type and validator, GAPS.md, path-scoped rule, lint messages for ESLint, Biome and Stylelint, GitHub Actions gate, Claude Code PreToolUse hook, token contract test.
  - Scripts: `detect-stack.sh` (repository inventory) and `count-hardcoded.sh` (hardcoded value counts per directory), both read-only and POSIX sh.
