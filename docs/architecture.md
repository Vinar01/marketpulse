# Architecture and API

The ingestion worker reads exchange WebSocket messages, buffers them in a bounded queue, and batches writes into PostgreSQL. Deduplication uses trade identifiers. Tick data are partitioned by time, with an aggregation task maintaining candle data. Redis holds caches and request-limit counters.

FastAPI serves typed REST endpoints and broadcasts prices to dashboard subscribers. The React client displays market data and operational health. Prometheus collects API/worker metrics; Grafana provides operational dashboards.

The optional AI agent selects from a fixed list of read-only tools with typed arguments. Application code constructs parameterized database queries. Range/row limits, statement timeouts, and a read-only database role constrain the query path. This is an implemented boundary, not a claim that all prompt-injection or deployment risks are eliminated.

| Surface | Purpose |
|---|---|
| `/api/v1/symbols` | Tracked market symbols |
| `/api/v1/prices/latest` | Current price snapshots |
| `/api/v1/prices/{symbol}` | Paginated tick history |
| `/api/v1/ohlcv/{symbol}` | Candle data |
| `/api/v1/market/summary` | Cross-symbol market summaries |
| `/api/v1/ask` | Optional natural-language query endpoint |
| `/api/v1/ask/tools` | Inspectable AI tool capabilities |
| `/ws/prices` | Live price WebSocket |
| `/health/live`, `/health/ready` | Liveness and dependency readiness |
| `/metrics` | Prometheus metrics |

Interactive API schemas are served at `/docs`. Market endpoints use an `X-API-Key`; the browser WebSocket uses the documented query parameter. Full account/tenant authorization is not implemented.
