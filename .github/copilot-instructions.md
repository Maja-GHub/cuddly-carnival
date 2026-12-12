# Copilot instructions

## Project context

This is a pnpm/Turborepo monorepo for a Restack AI agent-orchestration boilerplate. `apps/frontend` is the Next.js/React UI; `apps/backend`, `apps/mcp_server`, and `apps/webhook` are Python services; `packages/database` contains migrations/demo data; `packages/ui` contains shared React components. Local infrastructure is defined in Docker Compose and includes PostgreSQL, ClickHouse, and Restack-related services. Python apps target Python 3.12; the frontend uses Node.js 20+ and pnpm 10.

## Setup and validation

- Install the workspace: `pnpm install --frozen-lockfile`.
- First-time local setup: `pnpm localsetup`; start development with `pnpm localdev` (requires Docker and valid environment configuration from `.env.example`).
- Match CI lint/type checks: `pnpm lint --filter='boilerplate-frontend' --filter='@workspace/ui'` and `pnpm --filter='boilerplate-frontend' --filter='@workspace/ui' type-check`.
- Python lint: in each of `apps/backend` and `apps/mcp_server`, run `uv sync --frozen` then `uv run ruff check .`; in `apps/webhook`, run `uv sync --frozen` then `uv run ruff check src`.
- Documentation lint: `pnpm vale`.
- `pnpm build` runs the Turbo build. CI currently defines lint/type-check jobs, not a general automated unit-test suite. Files named `test_webhook.py` and `test_failing_mcp.py` are service/test scripts with runtime assumptions, not a repository-wide test command; inspect them before running.

## Working guidance

- Follow workspace/package boundaries and existing app-specific patterns; do not move shared functionality across apps/packages without a clear need.
- Keep secrets in local environment configuration and never commit `.env` values or credentials.
- Prefer focused checks for the affected app/package and report infrastructure-dependent checks that could not run.
- Do not reset Docker volumes or databases unless explicitly required.
