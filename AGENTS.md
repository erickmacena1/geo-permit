# Geo Permit

Event-driven pipeline that analyzes building permit applications against zoning rules. The geospatial validation core runs locally via FastAPI and is reused by an AWS Step Functions workflow.

## Stack

- **API:** FastAPI, SQLAlchemy 2 (sync), GeoAlchemy2, Alembic, pydantic-settings, uv
- **Database:** PostgreSQL + PostGIS (Docker Compose locally, RDS on AWS)
- **AWS:** Lambda (TypeScript ingestion, Python container validation), S3, DynamoDB, SQS with DLQ, Step Functions (Standard), ECR
- **Infra/CI:** Terraform, GitHub Actions with OIDC

## Commands

- Start local environment: `docker compose up -d`
- Run migrations: `alembic upgrade head`
- Seed zoning data: `python scripts/seed.py` (idempotent)
- Run tests: `pytest`
- Lint: `ruff check .`
- Check formatting: `ruff format --check .`

## Layout

```
app/api/       # HTTP routes — translation only
app/services/  # business logic — no FastAPI imports
app/db/        # connection, models, queries
app/config/    # settings from environment variables
data/          # GeoJSON seed data
scripts/       # seed script and utilities
tests/         # unit, integration, and API tests
infra/         # Terraform (F2+)
lambdas/       # AWS Lambda functions (F2+)
docs/adr/      # Architecture Decision Records
```

## Rules

- Keep routes thin: business logic belongs in `app/services/`; spatial queries belong in `app/db/`, never in route handlers.
- Reject invalid geometries with a reason; never auto-correct them.
- Use a projected CRS for area calculations — SIRGAS 2000 UTM 23S (EPSG:31983), not degrees.
- Never hardcode secrets; use environment variables (`.env` locally, Secrets Manager or IAM auth on AWS).
- Justify new dependencies in the PR description; stay within the current issue's scope.
- Write code, commits, issues, ADRs, and docs in English.
- Plan before coding, ask when a decision is unclear, and verify commands and paths before running them.
- When committing or opening a PR, follow [CONTRIBUTING.md](./CONTRIBUTING.md).

## Current phase

**F0 — Local geospatial API.** Keep work local to the API; `infra/` and `lambdas/` land in later phases.
