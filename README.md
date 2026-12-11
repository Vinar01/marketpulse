# MarketPulse

A real-time market-data platform with asynchronous exchange ingestion, a queryable time-series store, and an operations dashboard.

## Features

- WebSocket ingestion with reconnection, bounded queues, deduplication, and batched writes.
- Partitioned PostgreSQL storage, OHLCV aggregation, and Redis caching.
- FastAPI REST and WebSocket endpoints with pagination, API-key checks, and rate limiting.
- A React dashboard for prices, candles, service health, and natural-language queries.
- Typed, read-only AI query tools with argument validation and database restrictions.
- Prometheus metrics, Grafana dashboards, SQL migrations, and Docker configuration.

## How it fits together

The ingestion worker reads exchange messages into a bounded queue and writes batches into PostgreSQL. Time partitions and OHLCV aggregation organize the storage layer. Redis is used for cache entries and rate-limit counters rather than as the durable source of market data.

The API and worker are separate processes with distinct operational responsibilities. FastAPI serves the dashboard and broadcasts price snapshots, while Prometheus and Grafana expose service health. The optional AI agent selects from typed query tools; application code constructs parameterized statements and restricts the database connection used for those tools.

| Location | Responsibility |
|---|---|
| `app/ingest` | Exchange connections, writes, aggregation, and backfill |
| `app/api`, `app/core` | HTTP/WebSocket routes, settings, and infrastructure |
| `app/ai` | Tool schemas, validation, and agent loop |
| `frontend` | React dashboard and API client |
| `sql`, `ops`, `tests` | Migrations, monitoring, and verification |

## Stack

Python, asyncio, FastAPI, PostgreSQL, Redis, React, TypeScript, Vite, Prometheus, Grafana, and Docker.

## Run

Requires Docker with Compose.

```bash
cp .env.example .env
docker compose up --build
```

Open http://localhost:5173 for the dashboard and http://localhost:8000/docs for the API. The optional AI endpoint requires `ANTHROPIC_API_KEY`; ingestion and the core API do not require it.

## Documentation

[Local development and checks](docs/development.md) · [Architecture and API](docs/architecture.md) · [Implementation status](docs/status.md)
