# Agentic Workflow Template

A reusable project starter for working with Codex and Claude Code from one shared set of project rules, briefs, decisions, handovers, and work logs.

## Start here

1. Open this repository root in your coding agent.
2. Read [AGENTS.md](AGENTS.md) and [the setup guide](docs/agent-workflow/setup.md).
3. Replace the project-specific placeholders in `AGENTS.md`, `docs/project-memory.md`, and `README.md`.
4. Create a brief from [the brief template](docs/briefs/TEMPLATE.md) before substantial work.
5. Review and trust the repository's hook configuration in your coding agent.

The shared hooks add project context at session start, reinforce the policy on each prompt, and ask for a worklog update when repository content changed. Hooks are guardrails; they cannot verify the accuracy of an agent's notes or replace human review.

## Repository map

- `AGENTS.md` — shared operating manual; `CLAUDE.md` imports it.
- `.codex/` and `.claude/` — client configuration only.
- `docs/agent-workflow/` — setup and concise policy digest.
- `docs/briefs/` — scoped work agreements.
- `docs/adr/` — durable architecture and tooling decisions.
- `docs/handover/` — current continuation state.
- `docs/project-memory.md` — verified shared project facts.
- `scripts/agent_hooks/` — shared hook implementations.
- `WORKLOG.md` — append-only session journal.

## Customize before use

Replace the sample project description and rules. Keep only rules that fit your project, especially around security, data, deployment, testing, and approvals. The default setup expects Python 3.10+ and Git for the hooks. Codebase memory and Superpowers are optional integrations; follow the setup guide to enable them.
