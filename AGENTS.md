# AGENTS.md

Conventions for contributing skills to this repository. `CLAUDE.md` imports this file; put every repository fact here.

## What this repository is

A collection of agent skills for design engineers (design systems, interfaces, motion, agent workflows), distributed two ways: `npx skills add noemuch/skills` (skills CLI) and the Claude Code plugin `grounded`, served by the marketplace `noemuch` in `.claude-plugin/`. It is documentation plus scripts: POSIX shell for read-only probes, and Node where a skill ships an engine. There is no build: every script runs as committed.

Skills are discovered from `skills/` automatically, and plugin commands from `commands/`. Adding either needs no manifest change. A command is a thin entry point: it loads a skill's action file and adds no rule of its own.

## Naming

- A skill that makes an area of the codebase answer is named `grounded-<domain>`: `grounded-design-system`, `grounded-motion`. "Grounded" means the system answers instead of the agent guessing.
- A tool the user runs by hand (a plugin command, a one-off generator) gets a short verb or noun: `readiness-check`.
- Each skill directory carries a `README.md`: what it does, its actions, how to install it alone. The root `README.md` stays a one-line-per-skill index.
- The name appears in two places: the directory under `skills/` and `name` in the `SKILL.md` frontmatter. They are identical: lowercase letters, digits and single hyphens, 64 characters at most.
- Renaming a skill means changing both, then `rg -n '<old-name>'` returns nothing.

## Skill layout

```text
skills/grounded-<domain>/
├── SKILL.md       entry point, at most 150 lines
├── actions/       one file per action: purpose, inputs, steps, stop conditions, completion criteria, output format
├── references/    knowledge loaded on demand; stacks/ for per-stack mappings
├── templates/     files proposed to the user's repository, adapted before use
├── scripts/       POSIX sh probes, Node where the skill ships an engine, vendor/ for third-party code
├── examples/      optional: a complete, runnable case built from neutral material
└── CREDITS.md     required when the skill vendors third-party code or assets
```

- `SKILL.md` frontmatter carries `name`, `description` and `license: MIT`. `description` is at most 1024 characters, states what the skill does, then "Use when" with concrete triggers.
- `SKILL.md` holds the doctrine in a few lines, the action routing table, the hard rules and the reference map. Everything else lives one link away.
- Links from `SKILL.md` go one level deep. A reference may link a sibling reference or a template.
- Every file states its purpose in its first lines. Templates say they are templates and what to replace.

## Scripts and vendored code

- **Shell first.** A probe that reads a repository is POSIX sh, read-only, with deterministic output.
- **Node when a skill ships an engine** that a shell cannot be: a headless browser, a renderer. A Node script is an `.mjs` file that runs on Node 18 or later as committed, with no `package.json` and no install step in this repository. It writes only into a folder the user names, prints plain text, and exits 1 on a failure it names.
- **Prerequisites are named, never installed.** The tools a script drives (a browser driver, `ffmpeg`) are listed in the skill's `SKILL.md` with the command that verifies them. A missing tool is reported with its install command.
- **Vendored code** lives in `scripts/vendor/<name>/` with the project's `LICENSE`, a `VERSION` file and an `update.sh` that rebuilds it from the published package. It is never edited by hand. Vendored assets (a font for an example) sit beside their license file.
- **Credits.** A skill that vendors anything carries a `CREDITS.md`: the project, its authors, its license, where it lives in the skill, and the projects it credits itself. Generated output that embeds vendored code carries that code's notice.
- **Examples** are built from neutral material written for the skill. Nothing captured from a private product goes into `examples/`.

## The doctrine every skill applies to itself

- **Flag, don't invent.** A decision that belongs to the user's team (naming, deprecation, ownership, labels, exception reasons) is asked or logged, never decided by the skill.
- **Read-only by default.** An audit action writes its report only. A write action shows the diff of every existing file and waits for a yes.
- **Rules are mechanical.** Every generated rule is a binary condition, a grep-able pattern, a number or an explicit list, with the command that verifies it.
- **Evidence or silence.** Findings cite `path:line` or a command and its output.

## Writing

- English, imperative, positive: say what to do. Pair any "never" with what to do instead.
- No emojis. No em dashes or en dashes; write "0 to 10" for ranges.
- Banned in skill text and generated rules, except where a file defines the list: `appropriate`, `expected`, `consider`, `if needed`, `use your judgment`, `looks fine`.
- Concrete examples in code blocks. Neutral names: `@acme/ui`, `@acme/icons`. No company, client, product or person names. Two exceptions: a tool a skill drives or vendors is named where it is used, and the authors of vendored work are named in the skill's `CREDITS.md` and nowhere else, the address or the package name of their project aside.
- Vendored code and license files are third-party text: the rules of this section do not apply to them, and the checks below skip them.
- Sentence-case headings that carry their point.

## Checks before committing

```bash
# Frontmatter and manifests parse
node -e 'for (const f of [".claude-plugin/plugin.json", ".claude-plugin/marketplace.json"]) JSON.parse(require("fs").readFileSync(f, "utf8"))'
claude plugin validate .

# Scripts
shellcheck -s sh skills/*/scripts/*.sh skills/*/scripts/vendor/*/*.sh skills/*/templates/hooks/*.sh
for f in skills/*/scripts/*.mjs; do node --check "$f" || exit 1; done

# Dashes and banned words (hits allowed only in the files that define the list)
rg -n '[\x{2013}\x{2014}]' . -g '!**/vendor/**' -g '!**/OFL.txt'
rg -n -i -w -e appropriate -e expected -e consider -e 'if needed' -e 'use your judgment' -e 'looks fine' skills -g '!**/vendor/**' -g '!**/OFL.txt'
```

## Versioning

Bump `version` in `.claude-plugin/plugin.json` and add a `CHANGELOG.md` entry in the same commit as any change under `skills/`. Plugin users receive updates only when the version changes.
