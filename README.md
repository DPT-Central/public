# DataPulse Tech AI — Company Source of Truth

This repository is the canonical source of truth for DataPulse Tech AI.
It is readable by all team members and agents. Changes to `main` require a pull request.

## What Lives Here

| Directory | Purpose |
|-----------|---------|
| `/org` | Team directory, org structure, partners |
| `/projects` | Active engagements, pipeline, archive |
| `/clients` | Client profiles by sector |
| `/initiatives` | Strategic priorities and goals |
| `/agents` | Agent registry and capability profiles |
| `/standards` | Compliance posture, approved tech stack |

## Conventions

- **File naming:** `kebab-case.md` — e.g., `client-wisenbaker.md`, `project-fed-modernization.md`
- **No direct commits to `main`** — all changes via pull request
- **Agents pull before acting** — always read latest state before making decisions
- **Agents push via PR** — propose changes, do not force-push
- **Tags mark milestones** — e.g., `q1-2026`, `onboarding-v2`
- **Keep client PII and sensitive data out of this repo** — use `datapulse-ops` for sensitive state

## Companion Repositories

- `datapulse-ops` — Private agent coordination, task state, memory sync
- `datapulse-playbooks` — SOPs, runbooks, delivery standards

---
*DataPulse Tech AI LLC · Fairfax, VA · datapulsetech.ai*
