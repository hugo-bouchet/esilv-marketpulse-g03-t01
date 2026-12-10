# MarketPulse - Team G03-T01

![Course](https://img.shields.io/badge/course-MESIFI472326-1f6feb.svg)
![ESILV A4](https://img.shields.io/badge/ESILV-A4-111827.svg)
![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg)

MarketPulse is the team project of the ESILV A4 module **Python, Git, Linux** (MESIFI472326).

It loads daily market data for one instrument and its benchmark from a provider, normalizes it into canonical rows, compares the two series over the same period, and presents the same result in the terminal and in a Dash dashboard.

> Is the instrument outperforming or underperforming its benchmark over the same period and frequency?

## Market setup

| Item | Value |
|---|---|
| Instrument | AAPL - Apple Inc. |
| Benchmark | SP500 - S&P 500 |
| Lookback | 1 month |
| Interval | Daily |

## Provider and access mode

Final provider used by `main`:

```text
Bloomberg stage - APPROVED_SAMPLE
```

- Data source: `data/sample/bloomberg_reference_sample.json` (instructor-approved fallback fixture).
- The values are illustrative teaching data (September 2026), not certified market observations.
- **Live Bloomberg connectivity was not demonstrated.** APPROVED_SAMPLE is not LIVE Bloomberg evidence.
- Field mapping: [docs/BLOOMBERG_FIELD_MAPPING.md](docs/BLOOMBERG_FIELD_MAPPING.md)

The other providers remain available by changing `PROVIDER` at the top of `src/main.py`:

| `PROVIDER` | Displayed label | Requirement |
|---|---|---|
| `"bloomberg"` (default) | Bloomberg stage - APPROVED_SAMPLE | none (local fixture) |
| `"yahoo"` | Yahoo Finance | internet access |
| `"csv"` | CSV | none (`data/sample/prices.csv`) |

## Environment

- Python 3 (tested with Python 3.13)
- Git
- Internet access to install the dependencies (and for the optional `yahoo` provider)
- No Bloomberg Terminal, account or credential is required in APPROVED_SAMPLE mode

## Installation

```bash
git clone https://github.com/hugo-bouchet/esilv-marketpulse-g03-t01.git
cd esilv-marketpulse-g03-t01
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

# Linux / macOS
source .venv/bin/activate
```

On Windows, if PowerShell blocks the activation script, run first:
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

Install the direct dependencies (`yfinance`, `dash`, `plotly`):

```bash
python -m pip install -r requirements.txt
```

On Linux/macOS, use `python3` if `python` is not available.

## Run

Run the commands from the repository root.

### Terminal

```bash
python src/main.py
```

Expected key lines:

```text
Provider
Bloomberg stage - APPROVED_SAMPLE
...
AAPL period return      : +6.48%
SP500 period return     : +2.15%
Relative performance    : +4.33 percentage points
```

### Dashboard

```bash
python src/dashboard.py
```

Then open <http://127.0.0.1:8050/> in a browser. Stop the server with `Ctrl+C`.

The dashboard shows the provider, instrument, benchmark, lookback, interval, the three performance values and one base-100 chart containing both series.

## Architecture

```text
src/
├── main.py                   # build_market_snapshot(...) + terminal output
├── analytics.py              # alignment, period return, base 100, relative performance
├── dashboard.py              # Dash presentation, consumes build_market_snapshot()
└── providers/
    ├── __init__.py
    ├── yahoo_provider.py     # Yahoo Finance -> canonical rows
    └── bloomberg_provider.py # Bloomberg stage (APPROVED_SAMPLE) -> canonical rows
```

Acquire once, normalize once, calculate once, present many times: the terminal and the dashboard both use the same snapshot returned by `build_market_snapshot(...)`.

## Evidence

Checkpoint evidence is stored per student:

```text
evidence/checkpoint-a/<github-username>/
evidence/checkpoint-b/<github-username>/
evidence/checkpoint-c/<github-username>/
```

## Team

See [TEAM.md](TEAM.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

No password, API key, token, Bloomberg credential or other secret is stored in this repository.
