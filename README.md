# CopilotForge Demo

A safe demo repository used by [CopilotForge](https://github.com/roy2392) Piv Loop to demonstrate end-to-end agent workflows: blueprint pick → worktree → DAG execution → PR.

## What lives here

This repo is intentionally tiny. Piv Loop runs harness loops against it to:
- Open issues with `gh issue create`
- Spawn a worktree per work order
- Run blueprints (`fix-github-issue`, `refactor-safely`, `review-pr`)
- Open real PRs you can review and merge

## Structure

- `src/` — a deliberately simple Python package with one function to refactor / extend
- `tests/` — pytest baseline so loops have something to verify against
