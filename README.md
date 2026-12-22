<div align="center">

# 🧠 Agent Skills Daily

### One new, practical skill for AI agents — every single day.

[![Skills](https://img.shields.io/badge/skills-1-blueviolet?style=for-the-badge)](skills/)
[![Daily Updates](https://img.shields.io/badge/updates-daily-success?style=for-the-badge)](https://github.com/baron23324458/agent-skills-daily/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/baron23324458/agent-skills-daily?style=for-the-badge&color=orange)](https://github.com/baron23324458/agent-skills-daily/commits/main)
[![Stars](https://img.shields.io/github/stars/baron23324458/agent-skills-daily?style=for-the-badge&color=yellow)](https://github.com/baron23324458/agent-skills-daily/stargazers)
[![Forks](https://img.shields.io/github/forks/baron23324458/agent-skills-daily?style=for-the-badge&color=teal)](https://github.com/baron23324458/agent-skills-daily/forks)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)
[![No Duplicates](https://img.shields.io/badge/duplicates-never-red?style=for-the-badge)](catalog.json)

</div>

---

## ✨ What is this?

**Agent Skills Daily** is a growing library of reusable *skills* for AI agents.
Each skill is a self-contained playbook — when to use it, the exact workflow,
guardrails, examples, and a final quality checklist — written so any capable
agent can pick it up and execute it reliably.

A **new skill is added every day**. No duplicates, ever: every skill is
registered in [`catalog.json`](catalog.json) and checked against the full
catalog before it is published.

## 📚 Skill Catalog

| # | Skill | Category | Added | What it does |
|---|-------|----------|-------|--------------|
| 001 | [Evidence-First Research](skills/001-evidence-first-research/SKILL.md) | Research | 2026-12-22 | Answer questions from verified sources, not vibes — claim-by-claim evidence, freshness checks, and honest uncertainty. |

> 🔢 **Total skills: 1** · 🗓️ **Cadence: 1 new skill / day** · 🚫 **Duplicates: 0**

## 🗂️ Repository Structure

```text
agent-skills-daily/
├── README.md                  # You are here — badges, catalog, guide
├── catalog.json               # Machine-readable registry (dedup source of truth)
├── CONTRIBUTING.md            # How to propose a skill without duplicating one
├── LICENSE                    # MIT
├── templates/
│   └── SKILL-TEMPLATE.md      # The template every new skill follows
└── skills/
    └── 001-evidence-first-research/
        └── SKILL.md           # One folder per skill, numbered forever
```

## 🚀 How to Use a Skill

1. Browse the catalog above and open a skill's `SKILL.md`.
2. Drop the folder into your agent's skills directory, **or** paste the
   `SKILL.md` contents into your agent's instructions/context.
3. Trigger it with a matching request — each skill lists its own trigger
   phrases in the frontmatter `description`.

Each skill follows the same anatomy:

- **Frontmatter** — `name` + a trigger-rich `description`
- **When to use / when not to use**
- **Workflow** — numbered, executable steps
- **Guardrails** — the mistakes the skill exists to prevent
- **Examples** — good vs. bad output
- **Quality checklist** — verify before delivering

## 🧭 Categories in Rotation

Skills rotate across categories so the library stays broad, not repetitive:

`Research` · `Coding` · `Writing` · `Data` · `Productivity` · `Communication`
· `Finance` · `Web` · `Automation` · `Creativity` · `Safety` · `Planning`

## 🤝 Contributing

Suggestions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The one
hard rule: **check [`catalog.json`](catalog.json) first**. If a skill with the
same purpose already exists, improve that one instead of adding a duplicate.

## 📜 License

[MIT](LICENSE) — use these skills freely in your own agents and products.
A ⭐ star is always appreciated!
