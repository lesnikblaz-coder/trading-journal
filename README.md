# Trading Journal

A FastAPI backend for recording trades against a written strategy and reviewing how that strategy performs. Define a trading system, log bullish or bearish trades with their risk and execution details, and compare outcomes in units of initial risk (R). Gemini can review a trade against the system’s rules or answer questions using journal analytics.

**Stack** · Python 3.14 · FastAPI · Pydantic · SQLAlchemy · PostgreSQL 17 · Alembic · Redis 8 · Google Gen AI SDK · pytest

## Features

| Capability | What the API provides |
| --- | --- |
| Trading systems | Create and manage user-owned strategies with an asset class, timeframe, setup requirements, entry rules, and optional exit and risk-management rules. |
| Trade journal | Record entry, stop, exit, dollar and percentage risk, dates, and notes. A trade with an exit price can report realized P&L, percentage P&L, and an R-multiple. |
| Performance analytics | View system-wide or monthly totals, wins, losses, breakevens, win rate, average winner and loser in R, profit factor, and expectancy in R. |
| AI review | Send a trade and its associated strategy rules to Gemini for a structured review with setup quality, rule adherence, violations, and a summary. |
| AI analysis | Ask a question about a trading system. Gemini can call registered analytics tools for overall performance, monthly performance, symbol breakdowns, and recent trade history. The response reports the tools used. |
| Authentication | Argon2 password hashing, short-lived JWT access tokens, and rotating refresh tokens stored as hashes in PostgreSQL and delivered in an HTTP-only cookie. |

## Architecture

```text
HTTP client
    |
    v
FastAPI routers + Pydantic schemas
    |  Authentication and Redis-backed rate limits
    v
Services: auth, trading systems, trades, analytics, AI
    |                            |
    v                            v
Async SQLAlchemy repositories    Gemini client
    |                            |  Validated, bounded tool calls
    v                            v
PostgreSQL                       Analytics service and repositories
```

- [`app/routers/`](app/routers/) defines the HTTP API. [`app/dependencies.py`](app/dependencies.py) wires request-scoped database sessions, authenticated users, services, and rate limiters.
- [`app/services/`](app/services/) holds business logic and calculations. [`app/repositories/`](app/repositories/) handles persistence and scopes journal queries by user. [`app/database/`](app/database/) defines the ORM models, and [`alembic/`](alembic/) tracks schema changes.
- [`app/ai/`](app/ai/) contains the Gemini adapter, review prompt, tool definitions, and registry. Tool arguments are validated before dispatch, and the server passes the authenticated user and trading system IDs to the analytics layer.

## Run locally

Install Git and Docker with Compose, and start the Docker engine. The image uses Python 3.14.4. Compose runs PostgreSQL and Redis alongside the API.

```bash
git clone https://github.com/lesnikblaz-coder/trading-journal.git
cd trading-journal
```

Create `.env` in the repository root. Replace the example signing secret and Gemini key with your own values.

```dotenv
DB_USER=journal
DB_PASSWORD=journal_dev_password
DB_HOST=postgres
DB_PORT=5432
DB_NAME=trading_journal

TEST_DB_HOST=postgres
TEST_DB_PORT=5432
TEST_DB_NAME=trading_journal_test

SECRET_KEY=replace-with-a-long-random-secret
GEMINI_API_KEY=replace-with-your-gemini-api-key
REDIS_URL=redis://redis:6379/0
ENVIRONMENT=development
```

```bash
docker compose up -d postgres redis
docker compose exec postgres pg_isready -U journal -d trading_journal
docker compose run --rm --build app alembic upgrade head
docker compose up -d app
```

Run the migration after PostgreSQL reports that it is accepting connections. Then open [Swagger UI](http://localhost:8000/docs), [ReDoc](http://localhost:8000/redoc), or the [OpenAPI document](http://localhost:8000/openapi.json). A request to `GET /` returns `{"status":"TRUE"}`.

### Configuration

| Setting | Behavior |
| --- | --- |
| `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME` | Required PostgreSQL settings. The application uses asyncpg and Alembic uses psycopg2. Inside Compose use `postgres:5432`. From the host use `localhost:5433`. |
| `TEST_DB_HOST`, `TEST_DB_PORT`, `TEST_DB_NAME` | Required at import time. Tests use these settings with the same database credentials and need a separate database. |
| `REDIS_URL` | Required. Startup checks connectivity. The auth router is limited to 5 requests per minute, authenticated journal and analytics routes to 120 per minute per user, and AI routes to 10 per minute per user. |
| `SECRET_KEY`, `ALGORITHM` | JWT signing secret and algorithm. The algorithm defaults to `HS256`. |
| `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS`, `REFRESH_COOKIE_EXPIRE_TIME` | Defaults are 15 minutes, 30 days, and 2,592,000 seconds respectively. |
| `ENVIRONMENT` | Defaults to `development`. Setting it to `production` adds the Secure attribute to the refresh cookie, so clients need HTTPS to send it. |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | The key is required by configuration. The source default is `gemini-3.8-flash`. Set `GEMINI_MODEL` to a compatible model available to your Gemini account if needed. |
| `MAX_AI_TOOL_ITERATIONS`, `MAX_AI_TOOL_CALLS` | Default limits of 5 tool iterations and 10 tool calls for system analysis. |

## API

Register with `POST /auth/register` using JSON with `email` and `password`. Send the returned `access_token` as `Authorization: Bearer <token>` on journal, analytics, and AI requests. In Swagger UI, use **Authorize** with your email in the username field and your password.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | Create an account and issue tokens. |
| POST | `/auth/login` | Sign in with JSON credentials. |
| POST | `/auth/token` | Sign in with form fields `username` (email) and `password`. |
| POST | `/auth/refresh` | Use the `refresh_cookie` cookie to rotate the refresh token and receive a new access token. |
| POST | `/auth/logout` | Revoke the supplied refresh token and clear its cookie. |
| POST, GET | `/trading-systems` | Create or list trading systems. |
| GET, PATCH, DELETE | `/trading-systems/{system_id}` | Read, update, or delete a trading system. |
| POST, GET | `/trading-systems/{system_id}/trades` | Record or list trades for a system. |
| GET, PATCH, DELETE | `/trades/{trade_id}` | Read, update, or delete one trade. |
| GET | `/analytics/{system_id}/overview` | View performance across a system’s trades. |
| POST | `/analytics/{system_id}/performance/month` | View monthly performance. Send JSON with `year` and `month`. |
| POST | `/trades/{trade_id}/ai-review` | Generate a structured review of a trade and its system rules. |
| POST | `/trading-systems/{system_id}/ai-analysis` | Ask a question with a JSON `question` field. |

### Try a complete journal entry

In Swagger UI, authenticate and send this body to `POST /trading-systems`.

```json
{
  "name": "Daily Pullback",
  "asset_class": "STOCKS",
  "timeframe": "1d",
  "setup_requirements": "Pullback within an established uptrend",
  "entry_rules": "Wait for a daily close above the prior session high",
  "stop_loss_rules": "Place the initial stop below the pullback low"
}
```

Copy the returned `id` into `POST /trading-systems/{system_id}/trades` and send this example.

```json
{
  "symbol": "NVDA",
  "direction": "BULLISH",
  "entry_price": "100",
  "stop_loss_price": "95",
  "exit_price": "110",
  "dollar_risk": "100",
  "percent_risk": "1",
  "notes": "Entered after the daily confirmation."
}
```

The price move is $10 per unit against $5 of initial price risk. That gives **+2R**, **+$200** in calculated P&L, and **+2%** based on the supplied 1% account risk. Use the system overview endpoint to see how the trade contributes to the aggregate metrics.

## Tests

With PostgreSQL running and accepting connections, create the dedicated test database once. Adjust the user and database name if you changed the example configuration.

```bash
docker compose exec postgres createdb -U journal trading_journal_test
docker compose run --rm --build tests
```

The integration fixtures create and drop ORM tables in the test database and roll back each test transaction. Point `TEST_DB_NAME` at a disposable database. The API tests use HTTPX’s ASGI transport, override rate limiting, and mock the Gemini client.

| Suite | Command | Coverage in the repository |
| --- | --- | --- |
| Unit | `docker compose run --rm tests pytest tests/unit` | Service behavior, trade and overview calculations, and Gemini tool orchestration with a mocked SDK. |
| Integration | `docker compose run --rm tests pytest tests/integration` | PostgreSQL-backed auth, trading-system, and trade requests, including refresh-token rotation and cross-user access checks. |
| Gemini evaluation | `docker compose run --rm app python -m tests.evals.run_evals` | Separate live Gemini script that prints answers and tool-selection results using mocked analytics data. Requires a valid API key and a supported model. |
