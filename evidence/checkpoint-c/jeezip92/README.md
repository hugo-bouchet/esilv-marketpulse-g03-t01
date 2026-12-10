# Checkpoint C - jeezip92

- Student: Jules Matignon
- GitHub username: @jeezip92
- Team: G03-T01 - `hugo-bouchet/esilv-marketpulse-g03-t01`
- Checkpoint: C (TD09-TD12 - Integration and Release)

## Final provider / access mode

`Bloomberg stage - APPROVED_SAMPLE`

The data comes from the instructor-approved fallback fixture `data/sample/bloomberg_reference_sample.json`.
Live Bloomberg connectivity was not demonstrated: these screenshots are not LIVE Bloomberg evidence.

## Evidence files

| File | What it shows |
|---|---|
| `01_final_market_data.png` | `python src/main.py` on merged `main`: provider/mode, AAPL vs S&P 500, 1 month, Daily, the two period returns and the relative performance |
| `02_dash_dashboard.png` | `python src/dashboard.py` in the browser: provider, instrument, benchmark, lookback, interval, three performance values, base-100 chart with both series |
| `03_final_pull_request.png` | My final integration PR "chore: prepare MarketPulse final release", reviewed and merged |
| `04_reproducible_run.png` | Fresh clone in a new folder + new venv + `python -m pip install -r requirements.txt` + `python src/main.py` on the final merged code |

## My contribution (TD09-TD12)

- PR #12 `docs: map Bloomberg stage to MarketPulse` - Bloomberg field mapping (TD09)
- PR #13 `feat: add Bloomberg provider boundary` - `src/providers/bloomberg_provider.py`, APPROVED_SAMPLE provider and its wiring in `main.py` (TD10)
- PR #14 `docs: fill Bloomberg field mapping` - fixed the mapping file committed empty
- PR #16 `chore: prepare MarketPulse final release` - TD12 cleanup, README, dependency check (fresh run shown in 04_reproducible_run.png)

## Explanation

- **Provider**: `bloomberg_provider.py` reads the approved fixture, selects the series by Bloomberg identifier (`AAPL US Equity`, `SPX Index`) and keeps those identifiers inside the provider boundary.
- **Canonical rows**: every provider returns rows `date, ticker, open, high, low, close, volume` with canonical tickers `AAPL` / `SP500`.
- **Analytics**: `analytics.py` aligns the two series on common dates, then computes period return, base 100 and relative performance.
- **Snapshot**: `build_market_snapshot()` in `main.py` builds the result once.
- **Terminal / Dashboard**: `main.py` and `dashboard.py` only display that same snapshot; the dashboard has no provider call and no formula.
- **Reproducibility**: repository + `requirements.txt` + Python 3 + documented commands = working application, checked from a fresh clone.
