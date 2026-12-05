# Contributing

This document explains how to contribute to the project.

## Reporting issues

Before opening an issue, check the existing ones to avoid duplicates. When creating a new issue, use the appropriate label (`phase:F0`–`F3`, `phase:wrap-up`) and a type label (`type:feat`, `type:chore`, `type:docs`, `type:test`, `type:infra`).

A good issue contains:

- **Context:** why this work exists, in 1–2 lines.
- **Task:** the expected result, described in words — no code.
- **Done when:** a checklist of verifiable criteria (e.g., "command X returns Y").
- **Out of scope:** what this task does not cover.

If a criterion cannot be checked objectively, rewrite it.

## Proposing changes

### Branches

Create a short-lived branch from `main`, named `type/N-short-description`, for example `feat/3-health-endpoint`. One branch per issue.

### Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat(scope): description`
- `fix(scope): description`
- `docs(scope): description`
- `test(scope): description`
- `chore(scope): description`
- `refactor(scope): description`

Keep each commit small and focused. The scope is optional but encouraged when it clarifies the change.

### Pull requests

- Open one PR per issue, with `Closes #N` in the description.
- Keep the PR small and reviewable. If it grows, split it.
- The PR body should summarize what changed and why, and link the issue.
- Ensure the CI checks (lint, tests, build) are green before requesting review.

### Merging

All merges into `main` are squash merges, preserving a clean linear history with one commit per task. Branches are deleted automatically after merge.

## Architecture rules

- HTTP routes only translate requests; business logic lives in the services layer.
- Spatial queries go through the data layer, never from route handlers.
- No secrets in the code — use environment variables.
- No new dependencies without justification in the PR description.
- No work outside the scope of the current issue.

## Running the project

See the [README](./README.md) for setup instructions, commands, and architecture overview.