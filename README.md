<h1 align="center">skillforge</h1>

<p align="center">
A toolkit for building and maintaining your own catalog of "skills" —
markdown context files that give AI coding agents (Claude Code, Gemini CLI,
Codex CLI) the rules, tables, conventions, and gotchas of your codebase or
domain.
</p>

## Why skillforge?

Tribal knowledge is the kind of context an AI agent can't infer from
reading the code: why a constraint exists, which tables you actually
query, the gotcha that bit your team last quarter. `skillforge` gives
you a structured way to capture that context once and ship it to whichever
agent you (or your colleagues) use.

It is opinion-light: you bring the categories, the personas, and the
content. The toolkit handles indexing and installation.

## What's in the box

- **`skillforge-help`** — auto-generated navigator over your catalog.
- **`generate-skill-from-notes`** — workflow that turns rough notes /
  brain-dumps into well-formed `SKILL.md` files.
- **Install scripts** for Claude Code, Gemini CLI, and Codex CLI.
- **`scripts/regen_index.py`** — keeps the README index and per-category
  refs in sync with your skills' frontmatter.
- **`scripts/lint.sh`** — validates frontmatter and catches drift.

## Install

### Claude Code
```bash
git clone <your-repo-url> skillforge
cd skillforge
./install.sh
```

### Gemini CLI
```bash
./install-gemini.sh
```

### Codex CLI
```bash
./install-codex.sh
```

The scripts copy `skills/<name>/` into the relevant CLI's `skills/`
directory (`~/.claude/skills/`, `~/.gemini/skills/`, `~/.codex/skills/`).
Each managed directory gets a `.skillforge-managed` marker so future
updates can overwrite without prompting and so `./uninstall.sh` only
removes what skillforge installed — your personal skills are left alone.

To uninstall:
```bash
./uninstall.sh
```

## This repo is yours

After cloning, treat skillforge as **your** repo. You're expected to:

- Edit `README.md` to describe your team's catalog.
- Edit `skillforge.toml` to define your own categories and personas.
- Add your skills under `skills/`.
- Customize `templates/SKILL.md`, `CONTRIBUTING.md`, or anything else if
  it doesn't fit your workflow.

There is no upstream contract that tries to merge cleanly with your
changes. The price of that simplicity: `git pull` from skillforge
upstream **will** conflict with your customizations. Don't do that — see
the next section for how to pull engine updates safely.

## Updating skillforge

skillforge intentionally does not try to be auto-updatable. Instead, when
you want to pull engine improvements (new install support, regen script
fixes, lint rules), use the **copy-over flow**:

1. Clone the new version into a separate directory:
   ```bash
   git clone <skillforge-upstream> skillforge-new
   ```
2. Copy your own content over (everything below is *yours*; everything
   not listed comes fresh from upstream):
   ```bash
   cp -R old/skills/<your-skill>      skillforge-new/skills/   # repeat per skill
   cp    old/skillforge.toml          skillforge-new/
   cp    old/README.md                skillforge-new/          # if you customized it
   cp -R old/notes                    skillforge-new/          # if you keep brain-dumps
   ```
3. Verify the new repo:
   ```bash
   cd skillforge-new
   python3 scripts/regen_index.py
   ./scripts/lint.sh
   ./scripts/test.sh
   ```
4. When everything passes, replace your old directory with `skillforge-new`.

The files you typically copy are `skills/<your-skill>/`, `skillforge.toml`,
and (if customized) `README.md`. Everything else — `scripts/`,
`install-*.sh`, `uninstall.sh`, `templates/SKILL.md`, `tests/`, the two
shipped skills `skills/skillforge-help/` and `skills/generate-skill-from-notes/` —
should come from the new clone unchanged.

If you've customized one of the shipped skills, you'll need to merge by
hand. We try to keep them stable so this is rare.

## How it works

1. Write a `skills/<name>/SKILL.md` with YAML frontmatter declaring
   `name`, `description`, `category`, optional `short_description`, and
   optional `personas`.
2. Run `python3 scripts/regen_index.py` to refresh the auto-generated
   sections of `README.md` and `skills/skillforge-help/refs/`.
3. Run `./scripts/lint.sh` to validate frontmatter and confirm the
   index is in sync.
4. Install with one of the install scripts above.

## Authoring a skill

See [`CONTRIBUTING.md`](CONTRIBUTING.md). The short version: drop a
brain-dump into `notes/`, ask your agent to use the
`generate-skill-from-notes` skill on it, review the proposed
`SKILL.md`, run `regen_index.py`, run `lint.sh`.

## Configuration (`skillforge.toml`)

The catalog vocabulary lives in `skillforge.toml` at the repo root. It
defines:

- `[[categories]]` — the categories your skills can declare in their
  frontmatter, the order they appear in the README, and the human label /
  blurb shown for each.
- `[personas]` — *optional* mapping of persona slug → persona skill
  directory. When configured, `regen_index.py` will inject a table of
  matching skills into each persona's `SKILL.md` (between
  `<!-- BEGIN: AUTO-GENERATED PERSONA SKILLS -->` markers). Leave the
  table empty to disable.

Edit this file to fit your team's vocabulary; the default config ships
with three categories (`workflow`, `library`, `meta`) and no personas.

## Personas (optional)

A persona is a meta-skill that aggregates other skills by role. When
configured, `regen_index.py` injects a table of matching skills into
the persona's `SKILL.md` automatically.

**To create a persona:**

1. Create `skills/persona-<name>/SKILL.md` — use `category: meta` and
   include the injection markers somewhere in the body:
   ```markdown
   <!-- BEGIN: AUTO-GENERATED PERSONA SKILLS -->
   <!-- END: AUTO-GENERATED PERSONA SKILLS -->
   ```
2. Add the slug to `skillforge.toml`'s `[personas]` table:
   ```toml
   [personas]
   myname = "persona-myname"
   ```
3. Tag each skill you want listed under this persona with
   `personas: [myname]` in its frontmatter.
4. Run `python3 scripts/regen_index.py` — the table fills in automatically.

Remove the `[personas]` block from `skillforge.toml` to disable the
feature entirely (the markers in any existing persona `SKILL.md` become
inert).

## Skills

The list below is **auto-generated** by `scripts/regen_index.py` from each
skill's frontmatter. To browse the catalog interactively, see
[`skillforge-help`](skills/skillforge-help/SKILL.md).

<!-- BEGIN: AUTO-GENERATED SKILLS INDEX -->

### Manual do Repositório

Skills para gerenciar este próprio catálogo.

| Skill | Description |
|-------|-------------|
| [`generate-skill-from-notes`](skills/generate-skill-from-notes/SKILL.md) | Turn raw notes or brain-dumps into well-formed SKILL.md files. |
| [`persona-curator`](skills/persona-curator/SKILL.md) | Catalog curator persona for skillforge maintainers. |
| [`skillforge-help`](skills/skillforge-help/SKILL.md) | Auto-generated catalog navigator for this repo. |

<!-- END: AUTO-GENERATED SKILLS INDEX -->

## License

[MIT](LICENSE).
