# MarketPulse

A real-time market-data platform with asynchronous exchange ingestion, a queryable time-series store, and an operations dashboard.

## Features

- WebSocket ingestion with reconnection, bounded queues, deduplication, and batched writes.
- Partitioned PostgreSQL storage, OHLCV aggregation, and Redis caching.
- FastAPI REST and WebSocket endpoints with pagination, API-key checks, and rate limiting.
- A React dashboard for prices, candles, service health, and natural-language queries.
- Typed, read-only AI query tools with argument validation and database restrictions.
- Prometheus metrics, Grafana dashboards, SQL migrations, and Docker configuration.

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
