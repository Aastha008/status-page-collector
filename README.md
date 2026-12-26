# Status Page Collector

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](https://github.com/daily-project-factory/status-page-collector/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Framework: FastAPI](https://img.shields.io/badge/API-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![Validation: Pydantic](https://img.shields.io/badge/validation-Pydantic-E92063.svg)](https://docs.pydantic.dev/)

> **Automated multi-vendor infrastructure health aggregation engine.**  
> Monitor third-party SaaS dependencies, normalize disparate incident payloads into a unified domain model, stream real-time operational status to a terminal UI, and expose unified health feeds via HTTP endpoints.

---

## Problem Statement & Target Audience

Modern engineering organizations rely on dozens of SaaS, PaaS, and IaaS vendors—such as GitHub, AWS, Stripe, Twilio, and Datadog. When upstream operational disruptions occur, Site Reliability Engineers (SREs) and DevOps teams face critical friction:

1. **Information Fragmentation**: Outages force engineers to manually check multiple disparate vendor status pages, each built on different schema standards (Statuspage.io, Cachet, custom HTML status portals).
2. **Alert Fatigue & Noise**: Automated email or RSS alerts from vendors arrive out of order, lack structural context, or flood inbox channels during widespread internet outages.
3. **Observability Blindspots**: Internal monitoring systems (e.g., Datadog, Grafana) track internal microservices but often lack normalized, programmatic visibility into third-party component health.

**Target Audience**:
- **DevOps & Infrastructure Teams** looking to aggregate upstream vendor status into single-pane operational dashboards.
- **SRE & Platform Engineers** requiring structured JSON metrics of third-party dependencies for automated fallback routing.
- **NOC (Network Operations Center) Personnel** desiring a low-overhead, real-time Terminal User Interface (TUI) running on display hardware.

---

## Key Features

- **Multi-Provider Ingestion Engine**:
  Native support for parsing structured endpoints (Statuspage.io v2 REST API, Cachet API) alongside generic fallback HTML DOM scraping using `BeautifulSoup4`.
- **Incident State Normalization**:
  Transforms incompatible vendor payload schemas into strictly typed `Pydantic` domain models (`OperationalStatus`, `IncidentSeverity`, `UnifiedHealthState`).
- **Concurrent Scheduled Polling**:
  Leverages `APScheduler` for lightweight background polling threads with customizable, per-provider cron/interval checks and exponential backoff resilience.
- **Rich Terminal UI (TUI) Dashboard**:
  Live-updating terminal interface built with `Rich`, featuring status summary cards, degraded component feeds, and historical incident timelines.
- **Embedded REST API & Webhooks Engine**:
  FastAPI server exposing aggregate system health metrics (`/health`, `/v1/status`), provider filter feeds (`/v1/providers/{id}`), and manual trigger utilities (`/v1/poll`).
- **Extensible Architecture**:
  Modular ingestion pipeline allowing custom parser plugins for proprietary in-house status pages.

---

## Architecture & System Design

The system decouples data ingestion, data normalization, state storage, and presentation layers:

```text
               ┌────────────────────────────────────────────────────────┐
               │                Upstream Vendors / SaaS                 │
               └────┬──────────────────────┬──────────────────────┬─────┘
                    │ (Statuspage.io API)  │ (Cachet API)         │ (HTML DOM)
                    ▼                      ▼                      ▼
               ┌────────────────────────────────────────────────────────┐
               │             Ingestion Engine (src/core.py)             │
               │  - Requests Fetcher        - BeautifulSoup4 Parser     │
               └───────────────────────────┬────────────────────────────┘
                                           │
                                           ▼
               ┌────────────────────────────────────────────────────────┐
               │          Normalization Pipeline (src/core.py)          │
               │  - Map external states → Standardized Pydantic Enums   │
               └───────────────────────────┬────────────────────────────┘
                                           │
                                           ▼
               ┌────────────────────────────────────────────────────────┐
               │          State Store & Orchestrator (APScheduler)      │
               │  - Thread-safe Thread-Local / In-Memory State          │
               └──────────────┬──────────────────────────┬──────────────┘
                              │                          │
                              ▼                          ▼
               ┌─────────────────────────────┐  ┌──────────────────────────┐
               │   Rich TUI (src/dashboard.py)│  │ FastAPI (src/api.py)     │
               │   - Terminal Health Cards   │  │ - JSON REST Endpoints    │
               │   - Active Incident Feed    │  │ - Webhook / Poll Trigger │
               └─────────────────────────────┘  └──────────────────────────┘
```

### Module Responsibilities

| Module | Location | Responsibilities |
| :--- | :--- | :--- |
| **Domain Schemas** | `src/models.py` | Defines Pydantic validation models (`ProviderConfig`, `ComponentStatus`, `IncidentReport`, `UnifiedHealthState`). |
| **Ingestion Engine** | `src/core.py` | Handles HTTP connections, DOM parsing, schema mapping, and thread-safe in-memory state storage. |
| **Rich Dashboard** | `src/dashboard.py` | Renders terminal components, real-time live panels, color-coded status grids, and log feeds. |
| **FastAPI Service** | `src/api.py` | Exposes REST endpoints for querying operational state, trigger manually forced syncs, and serve healthchecks. |
| **CLI & Controller** | `src/main.py` | Application entry point managing arguments, launching the scheduler, TUI, or REST server daemon. |

---

## Technology Stack

- **Core Runtime**: Python 3.10+
- **Data Validation & Schemas**: [Pydantic v2](https://docs.pydantic.dev/)
- **Data Ingestion & Scraping**: [Requests](https://requests.readthedocs.io/), [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/)
- **Task Scheduling**: [APScheduler](https://apscheduler.readthedocs.io/)
- **Terminal UI Rendering**: [Rich](https://rich.readthedocs.io/)
- **HTTP Web Framework**: [FastAPI](https://fastapi.tiangolo.com/), [Uvicorn](https://www.uvicorn.org/)
- **Testing & Quality**: [pytest](https://docs.pytest.org/), [pytest-cov](https://pytest-cov.readthedocs.io/)

---

## Installation & Virtual Environment Setup

### Prerequisites

- Python 3.10 or higher installed.
- `git` installed.

### Step-by-Step Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/daily-project-factory/status-page-collector.git
   cd status-page-collector
   ```

2. **Create and activate a virtual environment**:
   ```bash
   # On macOS/Linux:
   python3 -m venv venv
   source venv/bin/activate

   # On Windows (PowerShell):
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Install dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## Environment Variables Configuration

The application reads system configuration from environment variables or a local `.env` file. Copy the provided sample file to get started:

```bash
cp .env.example .env
```

### Available Settings

| Variable | Type | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `POLL_INTERVAL_SECONDS` | `integer` | `60` | Default periodic refresh interval for scheduled background ingestion. |
| `HTTP_TIMEOUT_SECONDS` | `integer` | `10` | HTTP request timeout when contacting upstream vendor endpoints. |
| `API_HOST` | `string` | `127.0.0.1` | Network interface address to bind the FastAPI service. |
| `API_PORT` | `integer` | `8000` | Port number to expose the HTTP API server. |
| `LOG_LEVEL` | `string` | `INFO` | System logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). |
| `ENABLE_HTML_FALLBACK` | `boolean` | `true` | Enable DOM scraping parsing fallback if vendor JSON endpoints fail. |
| `PROVIDERS_CONFIG_PATH` | `string` | `providers.json` | Path to JSON manifest containing registered upstream vendor status URLs. |

---

## Usage

`Status Page Collector` can be launched in three modes: **Terminal UI Dashboard**, **Background Daemon Engine**, or **FastAPI REST Server**.

### 1. Launching the Interactive Terminal UI (TUI)

Renders a live updating terminal dashboard displaying provider status cards and active incident streams.

```bash
python -m src.main dashboard
```

Options:
- `--interval 30`: Override refresh interval to 30 seconds.

### 2. Launching the HTTP API Server

Starts the FastAPI server to serve operational state metrics over HTTP.

```bash
python -m src.main api --host 127.0.0.1 --port 8000
```

### 3. Launching Background Scheduler Daemon

Runs the headless monitoring engine in the background, logging incidents to system stdout.

```bash
python -m src.main daemon
```

---

### REST API Documentation & Endpoints

When the API server is active (`python -m src.main api`), OpenAPI documentation is interactively accessible at `http://127.0.0.1:8000/docs`.

#### Endpoints Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service self-check endpoint. |
| `GET` | `/v1/status` | Returns normalized aggregated state of all tracked providers. |
| `GET` | `/v1/providers/{id}` | Returns real-time health data for a specific provider ID. |
| `POST` | `/v1/poll` | Triggers an immediate manually forced poll across all providers. |

#### Sample API Query

```bash
curl -X GET "http://127.0.0.1:8000/v1/status" -H "accept: application/json"
```

#### Sample Response Body

```json
{
  "timestamp": "2023-10-27T14:32:00Z",
  "system_summary": {
    "total_providers": 3,
    "operational": 2,
    "degraded": 1,
    "major_outage": 0
  },
  "providers": [
    {
      "id": "github",
      "name": "GitHub",
      "provider_type": "statuspage_io",
      "overall_status": "operational",
      "updated_at": "2023-10-27T14:31:45Z",
      "components": [
        {
          "name": "Git Operations",
          "status": "operational"
        },
        {
          "name": "GitHub Actions",
          "status": "operational"
        }
      ],
      "active_incidents": []
    },
    {
      "id": "aws-us-east-1",
      "name": "AWS (us-east-1)",
      "provider_type": "html_scraper",
      "overall_status": "degraded_performance",
      "updated_at": "2023-10-27T14:31:50Z",
      "components": [
        {
          "name": "EC2 Direct Connect",
          "status": "degraded_performance"
        }
      ],
      "active_incidents": [
        {
          "id": "inc_98231",
          "title": "Increased latency in EC2 API requests",
          "severity": "minor",
          "created_at": "2023-10-27T14:10:00Z",
          "message": "Engineers are actively investigating packet drop in us-east-1a."
        }
      ]
    }
  ]
}
```

---

## Automated Testing

The suite uses `pytest` and includes unit tests for scraping, Pydantic schema validation, and FastAPI endpoint routes.

### Execute All Unit & Integration Tests

```bash
pytest
```

### Run Tests with Code Coverage Reporting

```bash
pytest --cov=src --cov-report=term-missing
```

### Target Specific Test Modules

```bash
# Test ingestion logic and normalizers
pytest tests/test_core.py

# Test API endpoints
pytest tests/test_api.py
```

---

## Project Structure

```text
status-page-collector/
├── .env.example            # Environment configurations template
├── .gitignore               # Ignored files and virtual environment rules
├── README.md               # Repository documentation
├── requirements.txt        # Third-party Python dependencies
├── src/
│   ├── __init__.py         # Package declaration
│   ├── api.py              # FastAPI server routes & payload serialization
│   ├── core.py             # Data ingestion, parsing engine & state store
│   ├── dashboard.py        # Rich Terminal UI components & layout renderer
│   ├── models.py           # Pydantic data schemas & state enums
│   └── main.py             # Entrypoint CLI interface (argparse/Click execution)
└── tests/
    ├── __init__.py         # Test package initialization
    ├── test_api.py         # HTTP API integration tests
    └── test_core.py        # Ingestion logic and parser unit tests
```

---

## Roadmap / Future Enhancements

- [ ] **Notification Webhook Engine**: Native integration with Slack incoming webhooks, PagerDuty, and Discord channels on status transitions.
- [ ] **Persistent Storage Drivers**: Support for SQLite and PostgreSQL backends to record long-term operational SLA trends.
- [ ] **Prometheus Exporter Metric Adapter**: Native `/metrics` endpoint exposing status indices for ingestion by Prometheus/Grafana.
- [ ] **Custom Plugin Framework**: Dynamic loading of external `.py` parser classes to simplify supporting non-standard vendor APIs.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details. Open-source under the Daily Project Factory portfolio.