# Interactive Live Engine

<div align="center">
  <img src="docs/live.banner.png" alt="Interactive Live Engine — infrastructure for interactive experiences controlled by live stream events" width="100%">
</div>

<p align="center">
  <strong>Modular Python infrastructure to transform live events into interactive experience outputs.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%20%E2%80%93%203.14-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12 to 3.14">
  <img src="https://img.shields.io/badge/FastAPI-API-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Status-in%20development-0EA5E9?style=for-the-badge" alt="Project in development">
  <a href="https://github.com/GabrielJalmeida/interactive-live-engine/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/GabrielJalmeida/interactive-live-engine/ci.yml?branch=main&style=for-the-badge&label=CI" alt="CI status"></a>
  <img src="https://img.shields.io/github/last-commit/GabrielJalmeida/interactive-live-engine?style=for-the-badge&color=64748b" alt="Last commit">
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#local-use">Local use</a> ·
  <a href="#tests-and-quality">Tests</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

> [!NOTE]
> **Current status — Phase 6:** the TikTok LIVE adapter was validated in controlled real sessions on 16/10/2026. The documented suite has 105 tests; CI validates Python 3.12, 3.13 and 3.14 on Windows. Automatic reconnection, prolonged sessions and durable output delivery are not yet validated or implemented.

---

<a id="about"></a>
## 📖 About

The **Interactive Live Engine** is a reusable backend base for creating experiences controlled by live stream events. The idea is to separate platform integration, event processing and each experience's logic, so that new experiences can reuse the same core.

The Core normalizes events received from a provider, forwards them to an active `InteractiveExperience` and publishes its `OutputEvent` via WebSocket. Persistence and deduplication are handled by the application layer, using SQLite by default.

**What this repository is:** modular infrastructure, development API and optional adapter for TikTok LIVE.

**What it is not yet:** a ready-to-install game, an included gameplay experience or a production-ready streaming solution. Gameplay logic must be provided by an Experience; the included diagnostic implementation serves to validate the provider integration.

### Design principles

- **Separation of responsibilities:** provider, event contracts, Runtime, persistence and realtime transport are distinct components.
- **Replaceable experiences:** each Experience implements a common lifecycle and event handling contract.
- **Opt-in integrations:** the TikTok LIVE provider is disabled by default and its library is imported on demand.
- **Explicit limits:** simulation and diagnostic endpoints are restricted to `development` and `test`.
- **Independent project:** the Engine does not import modules from the old `live-tiktok`/WORLD001 repository.

<a id="features"></a>
## ✨ Features

- 🧩 **Experiences Runtime** — registers, starts, queries and ends experiences implemented with the `InteractiveExperience` contract.
- 📥 **Event ingestion** — validates and normalizes events before forwarding them to the Runtime.
- 🔌 **Optional TikTok LIVE provider** — connects to a live stream and adapts external events to the Engine's internal contracts.
- 🗃️ **Persistence and deduplication** — records processing attempts and uses persistent keys for eligible events.
- ⚡ **Real-time outputs** — publishes `OutputEvent` envelopes via WebSocket to connected clients.
- 🧪 **Development tools** — provides routes to simulate events and a browser harness to inspect realtime messages.
- 📚 **Automatically documented API** — provides OpenAPI/Swagger through FastAPI.

<a id="technologies"></a>
## 🧰 Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,sqlite,git,github&perline=5" alt="Technologies: Python, FastAPI, SQLite, Git and GitHub">
</p>

| Layer | Technology | Role |
|---|---|---|
| Language | Python 3.12–3.14 | Implementation of the Core, Runtime and adapters |
| API | FastAPI + Uvicorn | HTTP API, WebSocket and OpenAPI documentation |
| Validation | Pydantic + pydantic-settings | Data contracts and validated configuration |
| Persistence | SQLAlchemy + SQLite | Event history and local deduplication |
| Migrations | Alembic | Creation and verification of the database schema |
| Tests and style | pytest + Ruff | Automated tests, lint and formatting |
| Optional provider | TikTokLive 7.0.1 | Unofficial integration with TikTok LIVE |

<a id="architecture"></a>
## 🧩 Architecture

The main flow separates event input, each Experience's logic and realtime delivery.

```mermaid
flowchart LR
    T["TikTok LIVE<br/>optional provider"] --> I["Ingestion and validation"]
    D["Simulation API<br/>development/test"] --> I
    I --> P[("SQLAlchemy<br/>SQLite")]
    I --> R["Engine Runtime"]
    R --> E["InteractiveExperience<br/>specific logic"]
    E --> O["OutputEvent"]
    O --> W["RealtimeManager<br/>WebSocket"]
    W --> C["Connected client"]
```

The Engine provides the contract and lifecycle for Experiences, but **does not include a default gameplay Experience**. `provider-diagnostics` is a diagnostic experience used to observe the provider flow, not a game.

<a id="getting-started"></a>
## 🚀 Getting started

### Prerequisites

- Python **3.12, 3.13 or 3.14**.
- Git.
- Internet access to install the dependencies.

The code does not intentionally depend on a specific operating system, but this repository's automated CI runs on **Windows**. macOS and Linux still need their own automated validation.

### 1. Clone the repository

```bash
git clone https://github.com/GabrielJalmeida/interactive-live-engine.git
cd interactive-live-engine
```

### 2. Create and activate a virtual environment

**Windows — PowerShell**

Use `py -3.12`, `py -3.13` or `py -3.14`, according to the installed and desired version. The examples below use Python 3.12.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows — CMD**

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate.bat
```

**macOS / Linux**

Use the executable of the compatible installed version (`python3.12`, `python3.13` or `python3.14`). Example with Python 3.12:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install the dependencies and configure the environment

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```

Create the local `.env` file from the example.

**PowerShell:**

```powershell
Copy-Item .env.example .env
```

**CMD:**

```bat
copy .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

The TikTok LIVE provider remains disabled by default. Do not change the `TIKTOK_LIVE_*` options to run the API and local tests.

### 4. Apply the migrations and run the tests

```bash
python -m alembic upgrade head
python -m alembic check
python -m pytest -q
```

### 5. Start the API

```bash
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload
```

With the server running:

- **Swagger / OpenAPI:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **Application liveness:** [http://127.0.0.1:8000/api/v1/health](http://127.0.0.1:8000/api/v1/health)
- **Realtime harness (development/test):** [http://127.0.0.1:8000/dev/realtime-harness](http://127.0.0.1:8000/dev/realtime-harness)

> [!WARNING]
> Keep the server at the local address `127.0.0.1`. Do not expose it to the public network without implementing and validating appropriate authentication, origin policy and operational configuration.

<a id="local-use"></a>
## 💡 Local use

### Main routes

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/v1/health` | Confirms that the HTTP application is responding; does not check provider, Runtime or database. |
| `GET` | `/api/v1/engine/state` | Queries the summarized state of the Runtime and the active Experience. |
| `GET` | `/api/v1/experiences` | Lists the Experiences registered in the current process. |
| `GET` | `/api/v1/providers/tiktok` | Queries the provider's operational state and counters, without returning payloads or user data. |
| `WS` | `/ws/events` | Receives `SYSTEM_READY` and `OutputEvent` envelopes; server → client only channel. |

The `/api/v1/dev/*` routes and the browser harness are available only outside `production`.

### Simulate an event without connecting to TikTok

With the API running, first start the diagnostic Experience:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/v1/dev/provider-diagnostics/start
```

Then send a simulated comment through the same ingestion service used by the providers:

```powershell
Invoke-RestMethod -Method Post `
  -Uri http://127.0.0.1:8000/api/v1/dev/events `
  -ContentType 'application/json' `
  -Body '{"type":"COMMENT","payload":{"text":"Olá, Engine!"}}'
```

Open the harness at [http://127.0.0.1:8000/dev/realtime-harness](http://127.0.0.1:8000/dev/realtime-harness) to inspect the WebSocket messages. The simulation goes through the application's ingestion path, but does not replace validation of a real stream.

<details>
<summary><strong>Configuration: environment variables</strong></summary>

The `.env.example` file contains the reference values. Do not include secrets or personal data in the repository.

| Variable | Function | Default value / example |
|---|---|---|
| `APP_ENV` | Environment: `development`, `test` or `production`. Development routes are not registered in production. | `development` |
| `APP_HOST` | Address declared in the configuration. The example command explicitly defines the Uvicorn host. | `127.0.0.1` |
| `APP_PORT` | Port declared in the configuration. The example command explicitly defines the Uvicorn port. | `8000` |
| `LOG_LEVEL` | Configured log level. | `INFO` |
| `WEBSOCKET_SEND_TIMEOUT_SECONDS` | Time limit for sending realtime messages. | `2.0` |
| `DATABASE_URL` | Database connection URL. SQLite is used by default. | `sqlite:///./data/interactive_live_engine.db` |
| `EVENT_RECORD_RETENTION_DAYS` | Record retention period, between 1 and 365 days. | `7` |
| `TIKTOK_LIVE_ENABLED` | Enables the external TikTok LIVE listener. | `false` |
| `TIKTOK_LIVE_USERNAME` | Stream user, without needing the `@` prefix. Required when the provider is enabled. | empty |
| `TIKTOK_LIVE_DIAGNOSTICS_ENABLED` | Allows automatically starting the diagnostic Experience when the provider is enabled and no Experience is active. Development/test only. | `false` |

</details>

<details>
<summary><strong>TikTok LIVE provider: prepare and validate a real session</strong></summary>

> [!IMPORTANT]
> The provider depends on `TikTokLive==7.0.1`, an **unofficial** third-party library that uses TikTok's internal interfaces and may stop working after external changes. Leave it disabled during ordinary development.

#### Install the optional dependency

```bash
python -m pip install -r requirements-provider.txt
python -c "from TikTokLive import TikTokLiveClient; from TikTokLive.events import CommentEvent, GiftEvent; print('TikTokLive import OK')"
python -m pytest -q
```

These commands install and verify the library; they do not start a stream nor automatically connect to a live stream.

#### Configure only for a diagnostic session

In the development `.env`, adjust:

```dotenv
TIKTOK_LIVE_ENABLED=true
TIKTOK_LIVE_DIAGNOSTICS_ENABLED=true
TIKTOK_LIVE_USERNAME=seu_usuario_sem_arroba
```

1. Start your live stream.
2. Start the API with the Uvicorn command presented above.
3. Open the harness at `/dev/realtime-harness`.
4. Query `GET /api/v1/providers/tiktok` to follow the state and counters.
5. When finished, shut down the API and return the two boolean options to `false`.

When both options are enabled in `development` or `test`, the application starts the diagnostic Experience if there is not yet an active Experience. Enabling only `TIKTOK_LIVE_DIAGNOSTICS_ENABLED` does not start a connection.

#### What was validated

In controlled real sessions on 16/10/2026, connection (`CONNECT`), comment (`COMMENT`), follow (`FOLLOW`), user entry (`JOIN`) and like (`LIKE`) events were observed. Provider shutdown was fixed and revalidated in a second real session.

This does **not** prove all event types, prolonged operation or behavior with the live stream offline and in transient failures. `GIFT` and `SHARE` events have not yet been validated in real sessions, and automatic reconnection/backoff is not implemented.

See the dependency's documentation and license: [TikTokLive on PyPI](https://pypi.org/project/TikTokLive/).

</details>

<details>
<summary><strong>Persistence, migrations and retention</strong></summary>

The Engine uses local SQLite by default. Relative database paths are resolved from the repository root and the data directory is created when necessary.

The `live_event_records` table maintains processing attempts and states (`RECEIVED`, `PROCESSED` or `FAILED`). The `event_deduplication_keys` table applies uniqueness by `(provider, provider_event_id)` on events with an eligible external identifier. If execution fails, the attempt record is preserved and the deduplication key can be released to allow a new attempt.

**Important limits:**

- Events without a reliable external identifier cannot be safely deduplicated.
- WebSocket is best-effort and uses in-memory delivery; a disconnected client may lose messages. Replay, outbox and durable delivery are not part of the current state.
- The default record retention is 7 days. Comments and mapped viewer identity may remain recorded until purging.
- Cleanup is not executed automatically inside the server.

To purge expired records manually or through an operational scheduler:

```bash
python -m scripts.purge_expired_event_records
```

Make a backup before any maintenance on a database containing important data. Protect the database file and its backups.

To recreate the schema in a development database, use `python -m alembic downgrade base`. **This command removes the tables managed by the migrations and may discard data.** Do not use it on a database with data to preserve.

The PostgreSQL driver is listed in `requirements-postgres.txt`, but the target database's concurrency and constraints still need to be validated before declaring persistence ready for sustained operation.

</details>

<a id="project-structure"></a>
## 🌳 Project structure

```text
interactive-live-engine/
├── backend/
│   ├── app/
│   │   ├── api/             # HTTP, WebSocket endpoints and development tools
│   │   ├── application/     # Event ingestion and use cases
│   │   ├── domain/          # Normalized contracts and event models
│   │   ├── experiences/     # Included diagnostic Experience
│   │   ├── persistence/     # SQLAlchemy, repository and database
│   │   ├── providers/       # Optional TikTok LIVE adapter
│   │   ├── realtime/        # Output sending management
│   │   └── runtime/         # Experience lifecycle and dispatch
│   ├── alembic/             # Database migrations
│   └── tests/               # Automated tests
├── clients/web/base/        # Browser WebSocket inspection harness
├── docs/
│   ├── adr/                 # Architectural decision records
│   └── architecture/        # Contracts and flow documentation
├── scripts/                 # Operational tasks, such as record purging
├── .env.example             # Safe local configuration example
├── requirements*.txt        # Main, development and extra dependencies
└── pyproject.toml           # Metadata, pytest and Ruff configuration
```

<a id="tests-and-quality"></a>
## 🧪 Tests and quality

Run the commands at the repository root, with the virtual environment activated:

```bash
python -m pytest -q
python -m ruff check .
python -m ruff format --check .
python -m alembic upgrade head
python -m alembic check
```

The automated suite uses doubles/fakes to verify the adapter without opening a real connection to TikTok. Real provider validation is a separate, opt-in procedure.

[GitHub Actions](https://github.com/GabrielJalmeida/interactive-live-engine/actions/workflows/ci.yml) runs tests, lint, formatting and migration checks on Windows runners with Python 3.12, 3.13 and 3.14.

<a id="roadmap"></a>
## 🧭 Roadmap

- [x] Modular Core, normalized contracts and Experiences Runtime.
- [x] Persistent event ingestion, validation and deduplication.
- [x] Realtime outputs via WebSocket and development harness.
- [x] SQLite persistence and migrations with Alembic.
- [x] Optional TikTok LIVE adapter and limited real diagnostic sessions.
- [ ] Verify installation and tests in a clean clone on the target machine.
- [ ] Validate concurrency and constraints with PostgreSQL.
- [ ] Validate offline/transient behavior and prolonged provider sessions.
- [ ] Decide, based on evidence, whether automatic reconnection/backoff is necessary.
- [ ] Assess durable output delivery according to demonstrated needs.

<a id="security-and-scope"></a>
## Security and scope

- Keep local development endpoints out of production.
- Do not expose the server publicly without appropriate authentication and operational policies.
- The TikTok LIVE provider remains disabled by default.
- The database may contain comments and viewer identifiers; respect the documented retention and protect backups.
- Review the modified AGPL-3.0 license informed by the TikTokLive package before distributing a commercial or closed application that incorporates it. The optional dependency does not eliminate the need to assess its conditions.

<a id="contribution-and-contact"></a>
## Contribution and contact

Suggestions, questions and problem reports can be recorded in the [repository Issues](https://github.com/GabrielJalmeida/interactive-live-engine/issues).

**Author:** [Gabriel Almeida](https://github.com/GabrielJalmeida)

---

<p align="center">
  Made to explore modular architecture, event processing and interactive experiences in live streams.
</p>
