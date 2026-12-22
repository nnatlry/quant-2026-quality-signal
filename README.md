# quant-2026-quality-signal: Thai equity alpha (QuantCU Final Project, Theme C)

A long-only Thai stock signal benchmarked to the SET100 TRI.
Signal: **Quality** (ROE TTM + sector-relative D/E). Comparison signal: **3-month reversal**.
Rebalanced quarterly on a point-in-time top-100-by-market-cap universe that includes delisted stocks.

- Signal definition and rationale: [`docs/SIGNAL.md`](docs/SIGNAL.md)
- Locked configuration: [`docs/FROZEN_CONFIG.md`](docs/FROZEN_CONFIG.md)
- Results: [`docs/results/`](docs/results/) (train, test, theme C extras, costs/configurations/risk, method check)
- Working log, every step and decision (Thai): [`docs/WORKLOG.md`](docs/WORKLOG.md)

## Reproduce every number

Requires Python 3.13. Everything runs offline from the CSVs in `data/raw/`.

```
git clone https://github.com/nnatlry/quant-2026-quality-signal.git && cd quant-2026-quality-signal
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
./run_all.sh
```

`run_all.sh` runs the steps below in order, runs the unit tests, then compares the five reports it
just wrote in `data/processed/` with the committed copies in `docs/results/`. It prints `match` for
each and exits non-zero if any number differs. A full run takes about 10 seconds.

| Step | Command | Output in `data/processed/` |
|---|---|---|
| 1 | `python scripts/build_benchmark.py` | `set100_tri_approx.csv` |
| 2 | `python scripts/build_quarterly.py train` | `universe_q.csv`, `returns_q.csv`, `signals_q.csv`, `checks_q.txt` |
| 3 | `python scripts/analyze_train.py train` | `train_report.md`, `train_series_q.csv` |
| 4 | `python scripts/build_quarterly.py test` | the same files with suffix `_test` |
| 5 | `python scripts/analyze_train.py test` | `test_report.md`, `test_series_q.csv` |
| 6 | `python scripts/theme_c_extras.py` | `theme_c_extras.md` |
| 7 | `python scripts/robustness.py` | `robustness_report.md`, `robustness_series_q.csv` |
| 8 | `python scripts/method_check.py` | `method_check.md` (self-written methods vs statsmodels/scipy) |
| 9 | `pytest -q` | 20 unit tests |

`data/processed/` is not committed; it is rebuilt by the steps above.

## Train / test split

Fixed in `src/natquant/config.py` before any experiment.

| Period | Dates | Portfolio formations |
|---|---|---|
| Train | 2016-01-04 to 2022-12-30 | 2016-06-30 to 2022-09-30 (26 quarters) |
| Test | 2023-01-03 onward | 2022-12-31 to 2026-03-31 (14 quarters, last held to 2026-06-30) |

The configuration was frozen in `docs/FROZEN_CONFIG.md` and committed before the test period was run.
The test period was run once.

## Data

| Data | Source | Location |
|---|---|---|
| SET100 price index, daily, 2014–2026, with dividend yield | SETSMART "Historical Indices" export (3 files) | `data/raw/setsmart/` |
| Full stock list, incl. delisted since 2016 | Efin `efin_set_stock_search` | `data/raw/efin/stock_list/` |
| Latest market cap of every stock (for screening) | Efin `efin_valuation_scan` | `data/raw/efin/mcap_latest/` |
| Candidate list and screening spot checks | built from the two above, plus Efin `efin_valuation_daily_get` | `data/raw/efin/candidates.csv`, `screen_mcap_points.csv` |
| Quarterly market cap, ROE (TTM), D/E, dividend yield for 219 stocks | Efin `efin_valuation_quarter_get` | `data/raw/efin/valuation_quarter/<SYMBOL>.csv` |
| Split-adjusted closes for market-cap jumps, delisting exits, restructurings | Efin `efin_market_price_history_get` | `data/raw/efin/return_overrides.csv` |
| Symbol changes and per-stock notes | manual | `data/raw/efin/restructure_map.csv`, `notes/data_quirks.md` |

**How the Efin data were fetched.** Efin was accessed through its connector, not an HTTP API, so the
code cannot download it. Each request was made through the connector and the result was saved
as CSV. `data/raw/efin/pull_log.csv` records every request: the tool, its parameters, the rows
returned and the time. `scripts/save_valuation_quarter.py` is the helper that wrote the
`valuation_quarter` files. To refresh the data, repeat the logged requests and overwrite the CSVs.

**Adjustments.** Efin prices are split-adjusted but not dividend-adjusted. The quarterly return is a
proxy: the change in market cap, plus DY/4 for dividends. Where the market cap jumped because of a
share issue or split, or the stock was delisted, the return uses real closes from
`return_overrides.csv` instead. Each row there states its source. Details are in
`src/natquant/quarterly.py` and the WORKLOG.

`data/raw/efin/month_ends.csv` is left over from an earlier monthly design and is not used.

## Benchmark

SETSMART gives the SET100 *price* index, not the TRI. `src/natquant/benchmark.py` approximates
the TRI by accruing the index's trailing dividend yield daily. The annual dividend contribution is
about right (2.5–5% a year), but its timing within the year is smoothed. Over the test period, the
cap-weighted return of the universe tracks this benchmark with a correlation of 0.997.

## Code

| File | Contents |
|---|---|
| `src/natquant/config.py` | paths and split dates |
| `src/natquant/setsmart.py`, `benchmark.py` | SETSMART reader, TRI approximation |
| `src/natquant/quarterly.py` | panel, publication lag, universe, return proxy and overrides, signals |
| `src/natquant/robustness.py` | portfolio weights with drift-adjusted turnover and costs, break-even cost, Deflated Sharpe, VaR/ES, relative drawdown, kill rule |
| `src/natquant/backtest.py` | quintiles, IC, top-N portfolio, factors, Newey-West OLS, performance, multiple-testing hurdles |
| `src/natquant/universe.py`, `total_return.py`, `checks.py`, `efin_cache.py` | from the earlier monthly design; not used by the pipeline (`universe.py` and `total_return.py` are still unit-tested) |
| `tests/` | publication lag, fiscal-year changes, jumps and exits, membership, look-ahead, OLS, turnover, hurdles |
