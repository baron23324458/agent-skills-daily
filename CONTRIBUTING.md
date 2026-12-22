# Contributing

Thanks for wanting to grow **Agent Skills Daily**! One new skill is published
every day, and suggestions are very welcome.

## The Golden Rule: No Duplicates

Before proposing a skill, search [`catalog.json`](catalog.json) and the
[`skills/`](skills/) folder. If a skill with the same purpose already exists:

- ✅ Open an issue or PR to **improve** the existing skill.
- ❌ Do not add a second skill that does the same job under a new name.

A new skill must have a distinct purpose, not just a distinct title.

## Proposing a Skill

Open an issue with:

1. **Name** — short, descriptive, kebab-case slug.
2. **Category** — Research, Coding, Writing, Data, Productivity,
   Communication, Finance, Web, Automation, Creativity, Safety, or Planning.
3. **Purpose** — one sentence: what failure mode does this skill prevent?
4. **Triggers** — phrases or situations that should activate it.

## Writing a Skill

- Follow [`templates/SKILL-TEMPLATE.md`](templates/SKILL-TEMPLATE.md) exactly:
  frontmatter, purpose, when/when-not, workflow, guardrails, examples, checklist.
- Write executable steps an agent can follow, not general advice.
- Keep it self-contained: no private data, no credentials, no personal details.
- Numbering is assigned at merge time in publication order (`NNN-slug`).

## Updating the Catalog

Every merged skill must also update, in the same PR:

- `catalog.json` — new entry + `total_skills`
- `README.md` — catalog table row, total count, and the skills badge
