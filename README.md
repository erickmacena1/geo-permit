# Geo Permit

> 🚧 **Under construction.** This project is in active development. The current phase is **F0 — Local geospatial API**; commands, endpoints, and the project layout may change as the scaffold is implemented.

A cloud-native pipeline that automates a fictitious building permit application. The applicant submits data and a polygon. The geometry is validated against zoning regulations, and the rules decide whether to approve or route it to a human. Finally, the building permit PDF is generated.

## Problem

Reviewing a building permit means checking the submitted geometry against zoning rules. Done by hand, this is slow and inconsistent. Geo Permit automates the deterministic checks and sends only the exceptions to a human reviewer.

## Architecture

- **Local validation core:** FastAPI API backed by PostgreSQL + PostGIS, running locally with Docker Compose.
- **AWS pipeline:** Event-driven ingestion (Lambda + SQS with DLQ) feeds a Step Functions workflow. The workflow runs the same validation logic in a Python Lambda container and, in the end, produces the permit PDF.

The local core and the AWS workflow share the same validation code, so rules behave the same in development and production.

## Stack

- **API:** FastAPI, SQLAlchemy 2 (sync), GeoAlchemy2, Alembic, pydantic-settings, uv
- **Database:** PostgreSQL + PostGIS (local via Docker Compose, AWS via RDS)
- **Ingestion (AWS):** Lambda (Node.js/TypeScript), S3, DynamoDB, SQS with DLQ
- **Orchestration (AWS):** Step Functions (Standard), Lambda (Python container image), ECR
- **IaC:** Terraform
- **CI/CD:** GitHub Actions with OIDC

## Project structure

```
app/
  api/          # HTTP routes (thin, no business logic)
  services/     # Business logic (no FastAPI imports)
  db/           # Database connection, models, queries
  config/       # Settings from environment variables
data/           # Seed data (GeoJSON)
scripts/        # Seed script and utilities
tests/          # Unit, integration, and API tests
infra/          # Terraform (F2+)
lambdas/        # AWS Lambda functions (F2+)
docs/
  adr/          # Architecture Decision Records
```

The directory tree is the target layout for the F0 scaffold.

## How to run

The local environment is being built in phase F0. Once the scaffold is in place, the workflow will be:

### Prerequisites

- Docker and Docker Compose
- [uv](https://docs.astral.sh/uv/)

### Commands

```bash
# Start PostgreSQL + PostGIS
docker compose up -d

# Apply database migrations
alembic upgrade head

# Load zoning seed data (idempotent)
python scripts/seed.py

# Run tests
pytest

# Lint and check formatting
ruff check .
ruff format --check .
```

## Roadmap

Current phase: **F0 — Local geospatial API** ([milestone](https://github.com/erickmacena1/geo-permit/milestone/1)).

The project is delivered in phases (F0–F3, followed by wrap-up); each phase is tracked as a GitHub milestone. See the [milestones](https://github.com/erickmacena1/geo-permit/milestones) for details.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for issues, branches, commits, and pull requests.

AI coding assistants should follow [AGENTS.md](./AGENTS.md). Claude Code loads those instructions through `CLAUDE.md`.

## License

[MIT](./LICENSE)
