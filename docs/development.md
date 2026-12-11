# Development

## Docker

```bash
cp .env.example .env
docker compose up --build
```

Compose includes PostgreSQL, Redis, a migration task, the API, ingestion worker, dashboard, Prometheus, and Grafana. The supplied passwords/API keys are development defaults, not production credentials. Before exposing a running service, change the environment settings and matching frontend build arguments.

## Native setup

Requires Python 3.12, Node.js, PostgreSQL, and Redis. The Makefile's database bootstrap helper assumes a Homebrew PostgreSQL layout; use an existing database or Compose services on other platforms.

```bash
make setup
make db
make migrate
make stack
```

Alternatively start only PostgreSQL/Redis through Compose, install the Python/frontend dependencies, and point `.env` at those services before running migrations and the API/worker. Keep `.env` untracked.

## Checks

```bash
make lint
make test
make redteam
cd frontend && npm ci && npm run build
```

Backend integration tests and the guardrail suite need a migrated PostgreSQL database and Redis. Use a dedicated disposable test database rather than an active ingestion database. The GitHub workflow provisions isolated services for these checks.

The AI loop has stubbed-client tests. `make evals` additionally needs an Anthropic API key and invokes a paid external service; it was not run during this repository cleanup. No live-model validation is claimed.

## Configuration and operations

`.env.example` documents database URLs, cache settings, exchange symbols, request limits, AI settings, and log level. SQL migrations are ordered and checksum-checked. The API and ingestion worker are separate processes; the worker should have a single active replica until coordination is implemented.

Deployment templates are supplied for common hosting setups, but their presence is not evidence of a deployed public application. See status.md for current limits.
