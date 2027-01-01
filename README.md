<div align="center">

# 🔎 Evidence-First Research

### An AI agent skill for answering from verified sources — not from memory.

[![Agent Skill](https://img.shields.io/badge/agent_skill-evidence_first_research-blueviolet?style=for-the-badge)](skills/evidence-first-research/SKILL.md)
[![Category](https://img.shields.io/badge/category-research-success?style=for-the-badge)](#what-this-skill-does)
[![Series](https://img.shields.io/badge/series-1_repo_1_skill-orange?style=for-the-badge)](#the-daily-series)
[![Last Commit](https://img.shields.io/github/last-commit/baron23324458/agent-skills-daily?style=for-the-badge&color=orange)](https://github.com/baron23324458/agent-skills-daily/commits/main)
[![Stars](https://img.shields.io/github/stars/baron23324458/agent-skills-daily?style=for-the-badge&color=yellow)](https://github.com/baron23324458/agent-skills-daily/stargazers)
[![Forks](https://img.shields.io/github/forks/baron23324458/agent-skills-daily?style=for-the-badge&color=teal)](https://github.com/baron23324458/agent-skills-daily/forks)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

</div>

---

## ✨ What This Skill Does

Agents fail research tasks in a predictable way: they answer from training
memory, dress it up with confident formatting, and never check whether the
fact is still true.

**Evidence-First Research** inverts that. Every load-bearing claim gets a
source, every source gets a freshness check, and uncertainty is reported as
uncertainty — never smoothed over.

Use it when the answer depends on facts that change (prices, schedules,
availability, versions, statistics), when the user is about to act on the
answer, or whenever being wrong would cost money, time, or credibility.

## 🚀 How to Use

1. Open [`skills/evidence-first-research/SKILL.md`](skills/evidence-first-research/SKILL.md).
2. Drop that folder into your agent's skills directory, **or** paste the
   `SKILL.md` contents into your agent's instructions/context.
3. Ask a factual question — triggers include *"is it true that…"*,
   *"what is the latest…"*, *"how much does X cost now"*, and *"check whether…"*.

## 🧭 The Workflow at a Glance

1. **Extract** the load-bearing claims behind the question.
2. **Rank** them by consequence — verify the expensive-to-be-wrong ones first.
3. **Go to the primary source** — a search snippet is a lead, not proof.
4. **Check freshness** — a page fetched today can hold last year's price.
5. **Cross-check** anything surprising with an independent source.
6. **Separate** verified facts, inferences, and unknowns in the answer.
7. **State the conditions** — date, place, variant, and quantity checked.

Full instructions, guardrails, examples, and the quality checklist live in
[`SKILL.md`](skills/evidence-first-research/SKILL.md).

## 🗓️ The Daily Series

This repository is part of a daily series by
[@baron23324458](https://github.com/baron23324458):

> **One new repository + one new agent skill, every day. No duplicates.**

Each skill gets its own repository so it can be starred, forked, and used
independently. [`catalog.json`](catalog.json) in this repo is the series
registry — every daily skill and its repository is recorded there so no
skill is ever repeated.

| Date | Skill | Repository |
|------|-------|------------|
| 2026-12-22 | Evidence-First Research | This repo |
| 2026-12-23 | Repro-First Debugging | [agent-skill-repro-first-debugging](https://github.com/baron23324458/agent-skill-repro-first-debugging) |
| 2026-12-24 | Audience-First Drafting | [agent-skill-audience-first-drafting](https://github.com/baron23324458/agent-skill-audience-first-drafting) |
| 2026-12-27 | Schema-First Data Cleaning | [agent-skill-schema-first-data-cleaning](https://github.com/baron23324458/agent-skill-schema-first-data-cleaning) |
| 2026-12-28 | Priority-First Task Triage | [agent-skill-priority-first-task-triage](https://github.com/baron23324458/agent-skill-priority-first-task-triage) |
| 2026-12-29 | Assumption-First Clarification | [agent-skill-assumption-first-clarification](https://github.com/baron23324458/agent-skill-assumption-first-clarification) 
| 2026-12-30 | Cashflow-First Budgeting | [agent-skill-cashflow-first-budgeting](https://github.com/baron23324458/agent-skill-cashflow-first-budgeting) |
| 2026-12-31 | Snapshot-First Web Monitoring | [agent-skill-snapshot-first-web-monitoring](https://github.com/baron23324458/agent-skill-snapshot-first-web-monitoring) |
| 2027-01-01 | Dry-Run-First Automation | [agent-skill-dry-run-first-automation](https://github.com/baron23324458/agent-skill-dry-run-first-automation) 

## 🤝 Contributing

Improvements to this skill are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 License

[MIT](LICENSE) — use this skill freely in your own agents and products.
A ⭐ star is always appreciated!

