# Agent Registry

This directory tracks all AI agents operating within DataPulse Tech AI.
Each agent has a profile in `/profiles/`.

## Active Agents

| Agent | Role | Profile |
|-------|------|---------|
| Doctore | Chief of Staff / Orchestrator | [profiles/doctore.md](profiles/doctore.md) |

## Agent Conventions

- Agents identify themselves by name in all commits and logs
- Agents pull latest state before acting
- Agents propose changes via PR — no direct commits to `main`
- Agents log significant actions to `datapulse-ops/logs/`
- Agents check this registry before spawning sub-agents to avoid duplication

## Adding an Agent

Create a new file in `/profiles/` following the template in `profiles/doctore.md`.
Submit via pull request.

---
*The strength of the ludus is knowing who stands beside you.*
