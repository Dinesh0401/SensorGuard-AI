<div align="center">

# SensorGuard AI

**Air-quality forecasting when sensor readings go missing**

Project · ML/MLOps research portfolio · v0.1

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![Python research CI](https://github.com/Dinesh0401/SensorGuard-AI/actions/workflows/ci.yml/badge.svg)](https://github.com/Dinesh0401/SensorGuard-AI/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569.svg)](LICENSE)

[Quick start](#quick-start) · [Site Link](https://dinesh0401.github.io/SensorGuard-AI/) [Experiment design](#experiment-design) · [Historical replay](#historical-replay) · [Research limits](#research-limits)

</div>

---

A sensor stops reporting. A forecasting model can still return a value, but the missing readings may cluster around the conditions that matter most. **SensorGuard AI measures what happens to forecast error and uncertainty when the missing readings follow different patterns.** It also demonstrates when a system might publish a forecast, flag it, or withhold it as inputs go stale.

> **Research question:** Under which sensor outage patterns do prediction intervals remain useful, and how does a freshness-based policy change coverage and forecast availability?

| Workflow | What you can run |
| --- | --- |
| **Synthetic benchmark** | Simulate hourly PM2.5-like readings, compare persistence and Ridge regression, and inspect error, interval coverage, width, and forecast availability. |
| **FastAPI demo** | Reproduce the synthetic experiment by seed through a read-only endpoint and interactive API documentation. |
| **OpenAQ historical data** | Audit candidate locations, ingest and validate historical measurements, and replay what was available by a decision cutoff. Provider access requires credentials. |

The public API serves **synthetic research outputs**. OpenAQ ingestion and replay are separate engineering workflows. Live monitoring and validated operational forecasts remain outside the current scope.

## Quick start

Install with **Python 3.11+** from a checkout of this repository.

```bash
git clone https://github.com/Dinesh0401/SensorGuard-AI.git
cd SensorGuard-AI
python -m venv .venv
```

Activate with `source .venv/bin/activate` on macOS/Linux or `.\.venv\Scripts\Activate.ps1` in PowerShell.

```bash
python -m pip install -e ".[dev]"
python -m sensorguard.cli run-demo --mechanism mnar --seed 17 --output artifacts/benchmark.json
```

The command prints the benchmark and writes `artifacts/benchmark.json`. It requires no provider credentials. Open the JSON and compare `models.persistence` and `models.ridge`. Each has overall metrics and a breakdown by policy status.

Start the API in the same environment:

```bash
uvicorn sensorguard.api:app --reload
```

| Endpoint | What to expect |
| --- | --- |
| [`/docs`](http://127.0.0.1:8000/docs) | Interactive API documentation |
| [`/health`](http://127.0.0.1:8000/health) | Process liveness and synthetic data mode |
| [`/v1/demo/experiment?mechanism=mnar&seed=17`](http://127.0.0.1:8000/v1/demo/experiment?mechanism=mnar&seed=17) | The same seeded synthetic benchmark via HTTP |

## Experiment design

```mermaid
flowchart TD
    A["Generate hourly station readings"] --> B["Mask readings with an outage scenario"]
    B --> C["Build features available at forecast time"]
    C --> D["Fit baselines and calibrate intervals"]
    D --> E["Score forecasts and freshness decisions"]
    A -->|"Withheld synthetic truth"| E
```

### Outage scenarios

| CLI value | What drives missing readings |
| --- | --- |
| `mcar` | Random masking independent of the readings |
| `mar` | Conditions visible in the simulated data |
| `mnar` | The hidden PM2.5-like value itself |
| `burst` | Contiguous blocks of missing readings |

The benchmark splits timestamps into **60% training, 20% calibration, and 20% testing**, in chronological order. Training and calibration use reported labels only. Withheld values are available to the evaluator for scoring in the test period.

**Persistence** carries forward the last available reading. **Ridge regression** uses lagged pollution and weather features. Both use the same time split and standard split-conformal intervals with a nominal 90% target.

| Metric | Question it answers |
| --- | --- |
| Mean absolute error | How far are the point forecasts from the simulated values on average? |
| Empirical coverage | How often does the simulated value fall within the prediction interval? |
| Mean interval width | How wide is the reported uncertainty range? |
| Selective coverage and published fraction | How often do intervals cover among retained forecasts, and what share of forecasts does the policy retain? |

### Forecast publication

The demo assigns a status using the age of the last reading. The retained subset includes both **Publish** and **Caution**.

| Reading age | Status | Intended display |
| --- | --- | --- |
| Up to 3 hours | **Publish** | Show the forecast |
| Over 3 hours, up to 12 hours | **Caution** | Show the forecast with a freshness warning |
| Over 12 hours | **Abstain** | Withhold the forecast |

These thresholds are a heuristic. Compare coverage alongside interval width and publication rate to see the trade-off.

## Historical replay

The OpenAQ path audits station data, validates measurements, and records source provenance with checksummed raw payloads and versioned observations. Replay distinguishes when a measurement was taken (`observed_at`) from when it was fetched (`fetched_at`) and persisted (`persisted_at`).

| Mode | How availability is determined |
| --- | --- |
| **Prospective** | Uses the latest eligible version fetched and persisted by the cutoff, with the observation time also at or before the cutoff. |
| **Retrospective** | Uses observation time and a configurable reporting delay to simulate historical availability. |

A missing upstream report establishes a reporting gap. The physical cause may be unknown. Review the [credential setup](docs/CREDENTIALS.md) before making provider requests.

```bash
python -m sensorguard.cli audit --help
python -m sensorguard.cli ingest --help
python -m sensorguard.cli replay --help
```

## Research limits

- Synthetic data provides a controlled comparison with known withheld values. A real outage generally leaves those values unobserved, and the missingness mechanism can be hard to identify.
- Standard split-conformal coverage relies on exchangeability. Temporal dependence and informative outages can violate that assumption, so the benchmark reports **empirical coverage under each simulated scenario**.
- Historical replay evaluates data availability under a recorded or assumed cutoff. Operational forecast validation requires a separate provider-backed study.

Read the [research protocol](docs/RESEARCH_PROTOCOL.md) for planned comparisons and claim boundaries, and the [project blueprint](docs/PROJECT_BLUEPRINT.md) for the broader research and product scope.

## Development

```bash
ruff check .
ruff format --check .
alembic upgrade head
pytest -q
```

[Research CI](.github/workflows/ci.yml) runs lint, formatting, database migrations, tests, and a fixed-seed benchmark. It uploads the benchmark JSON as a workflow artifact.

| Start here | Contents |
| --- | --- |
| [`experiment.py`](src/sensorguard/experiment.py) | Benchmark, split, baselines, and report metrics |
| [`ingest.py`](src/sensorguard/ingest.py) · [`replay.py`](src/sensorguard/replay.py) | Historical ingestion, validation, and replay |
| [`api.py`](src/sensorguard/api.py) · [`cli.py`](src/sensorguard/cli.py) | HTTP and command-line entry points |

Released under the [MIT License](LICENSE).
