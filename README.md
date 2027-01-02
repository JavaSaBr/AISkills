# AISkills

A personal catalog of skills to collect and improve for AI agents.

## Catalog

- [generate-branch-summary](skills/generate-branch-summary/SKILL.md)
- [prepare-for-ksp2-mod-dev](skills/prepare-for-ksp2-mod-dev/SKILL.md)
- [review-ksp2r-mod](skills/review-ksp2r-mod/SKILL.md)

## Specifications

The `docs/` directory contains reference specifications for use alongside skills:

- [KSP2 Redux mod API: observed reference](docs/ksp2-mod-dev-spec.md)

## Adding a skill

Create a directory for the skill under `skills/` and add a `SKILL.md` file.
Use a lowercase, hyphen-separated directory name matching the `name` field:

```text
skills/
  skill-name/
    SKILL.md
```

Start with this format:

```markdown
---
name: skill-name
description: What the skill does and when an agent should use it.
---

# Skill name

Instructions for the agent.
```

Add a link to the new skill in the catalog above. Include any supporting files
inside its directory and reference them from `SKILL.md`.

## Improving skills

Try each skill on representative tasks, refine its instructions based on the
results, and revisit it when the agent or workflow changes.
