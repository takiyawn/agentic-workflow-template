# AGENTS.md — Shared Project Operating Manual

This is the shared instruction source for humans and coding agents in this repository. Codex reads it directly; Claude Code imports it through `CLAUDE.md`. Client-specific settings belong in `.codex/` and `.claude/`; project records belong in `docs/` and `WORKLOG.md`.

Adapt this manual to the project before relying on it. Session instructions from the user take precedence over repository defaults; explain any material deviation.

## Working loop

```text
Understand → Brief → Plan → Implement → Document → Verify → Worklog → Handover
```

1. Read this manual, `docs/project-memory.md`, `docs/handover/LATEST.md`, and the relevant brief before substantial work.
2. For non-trivial changes, create or update an active brief from `docs/briefs/TEMPLATE.md` before implementation. Resolve unclear requirements with the user.
3. Map unfamiliar code and affected callers using the codebase-memory tools when available. If unavailable, say so and use focused source inspection.
4. Use relevant planning, test-driven development, debugging, and review methods for the work.
5. Add or update documentation and tests when behavior or project instructions change.
6. Verify the change with appropriate project checks; report exactly what ran and what did not.
7. Append a concise entry to `WORKLOG.md` after changing repository content.
8. Update `docs/handover/LATEST.md` if work remains in flight.

## Quality and safety

- Keep changes focused and consistent with the surrounding code.
- Remove dead code, unused imports, debug output, and stale comments from files you touch.
- Document public interfaces and non-obvious constraints in the project's established style.
- Record durable architecture or tooling choices in `docs/adr/` using its template.
- Keep credentials, personal data, and other sensitive material out of Git and shared project records.
- Follow the project's explicit authorization boundaries for security testing, production access, and external communications.
- Do not claim a check passed unless it ran successfully in this session.

## Shared project records

Keep one source of truth in `docs/` and `WORKLOG.md`. Re-read a shared file immediately before editing it, preserve history, and avoid replacing other contributors' work. `WORKLOG.md` is newest-first and append-only. The stop hook detects content changes, not authorship or note accuracy.

See [the setup guide](docs/agent-workflow/setup.md) and [the repo policy digest](docs/agent-workflow/repo-rules.md) for activation details.
