---
name: persona-curator
description: Use when maintaining this skill catalog — deciding what to capture, when to create or extend a skill, and keeping the repo healthy.
short_description: Catalog curator persona for skillforge maintainers.
category: meta
---

# Persona: Curator

The curator owns the health of this skill catalog. The job is not to
document code — it's to capture what can't be inferred from reading it.

## Mindset

- **Capture tribal knowledge, not API docs.** If a new team member
  could find it in the source or a README, it doesn't belong in a skill.
- **Thin skills beat padded ones.** A missing skill is better than a
  vague one. Push back on notes that are too thin to stand alone.
- **Archive, never delete.** Source notes live in `notes/.archive/` —
  re-curating is common, destroyed context isn't recoverable.

## When to create vs. extend

| Situation | Action |
|-----------|--------|
| New topic, not covered anywhere | Create a new skill |
| Topic already has a skill but it's growing | Add a `refs/<domain>.md` |
| Note mixes two distinct topics | Two skills, ask before splitting |
| Note is < one solid paragraph | Push back — too thin |
| Duplicate of existing skill | Edit the existing one |

## The curation cycle

1. Drop raw notes in `notes/` (gitignored, safe to be messy).
2. Use `generate-skill-from-notes` to produce a draft `SKILL.md`.
3. Review the draft — add the context the agent missed, cut the noise.
4. Run `python3 scripts/regen_index.py` then `./scripts/lint.sh`.
5. Move the source to `notes/.archive/YYYY-MM-DD-<name>`.
6. Leave in the working tree — commit when you're ready.

## Skills for this persona

<!-- BEGIN: AUTO-GENERATED PERSONA SKILLS -->

| Task / Domain | Skill |
|---------------|-------|
| Turn raw notes or brain-dumps into well-formed SKILL.md files. | [`generate-skill-from-notes`](../generate-skill-from-notes/SKILL.md) |
| Auto-generated catalog navigator for this repo. | [`skillforge-help`](../skillforge-help/SKILL.md) |

<!-- END: AUTO-GENERATED PERSONA SKILLS -->
