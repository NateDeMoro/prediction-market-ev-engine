# prediction-market-ev-engine

A real-time scanner that looks for positive-expected-value bets on U.S. sports prediction markets (Kalshi and Polymarket US) by pricing them against Pinnacle, the sharpest sportsbook. The question is whether these newer, thinner markets lag Pinnacle closely enough that you can buy below fair value after fees, and the test is whether those bets beat the closing line.

## How it works

1. **Collect.** Three pollers snapshot each venue to JSONL: Pinnacle every 15 s, Kalshi and Polymarket every 60 s, behind a shared rate limiter with 429 backoff.
2. **Match.** Each prediction-market contract is paired with its Pinnacle counterpart: moneylines, spreads, totals, team totals, half/period lines and player props.
3. **Fair price.** Pinnacle's two-way price is devigged multiplicatively (implied probabilities rescaled to sum to 1), then shrunk by a variance-proportional haircut, `p − k·p(1−p)` with `k = 0.064`.
4. **Edge.** The scanner walks the contract's ask ladder level by level under the venue's fee model (Kalshi 7%, Polymarket 3%) and keeps fills that clear an edge floor: 2% for team markets, 4% for player props, where Pinnacle limits are low and quotes noisier.
5. **Size.** Quarter-Kelly on the haircut fair probability, capped per bet.
6. **Safety.** Signals come only from fresh snapshots (Pinnacle at most 30 s old), and every placement re-fetches Pinnacle live so a stale line never reaches an order.
7. **Grade.** Each open bet captures Pinnacle's closing fair near start time; settlement records P&L, closing-line value (CLV) and fair-line drift. About 2 s after each paper fill the engine re-reads the order book to record how much of the fill was really there (diagnostic only).

It targets the 0.5 to 3 hour pregame window, where news moves Pinnacle first and the prediction markets follow with a lag, without competing against sub-second live-betting bots. The pricing core (odds conversion, devig, fee models, ladder walk, edge gate, Kelly) is C++17 exposed to Python through pybind11, with parity tests against the original Python.

## Results

Paper trading from 2026-04-25 to 2026-06-13 on a simulated $5,000 bankroll at quarter-Kelly. The bets beat Pinnacle's closing price by 1.9 percentage points on average, and 84% of them beat the close. Realized P&L is slightly negative, which is well within the variance for this many bets.

| Metric | Value |
|---|---|
| Settled bets | 1,116 (Kalshi 531, Polymarket 585) |
| Total staked (fees included) | $33,376, average $30 |
| Mean CLV (closing fair − fill price) | +1.88 pp, 95% CI [1.71, 2.05], n = 1,059 with a captured close |
| Bets that beat the closing line | 83.9% |
| Expected profit at closing fair | +$1,456 (+4.5% of stake) |
| Realized P&L | −$353 (−1.1% of stake) |
| SD of total P&L under closing fair | about $1,650 |
| Max drawdown | −$2,274 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/clv_histogram_dark.png">
  <img alt="Histogram of per-bet closing-line value: 84% of 1,059 bets beat the close, mean +1.9 percentage points" src="docs/figures/clv_histogram_light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/cumulative_pnl_dark.png">
  <img alt="Cumulative realized P&L versus expected P&L at the closing fair price over 1,059 bets: expected rises steadily to $1,456 while realized swings between about -$1,250 and +$1,350 and ends at -$290" src="docs/figures/cumulative_pnl_light.png">
</picture>

I use CLV as the main metric because P&L on about 1,100 bets is mostly noise. If every bet were priced exactly at its closing fair, total P&L would have mean +$1,456 and SD about $1,650, a 95% range of roughly −$1,800 to +$4,700, so −$353 cannot separate this strategy from break-even or from +4.5%. CLV converges much faster: a bet bought below the market's final consensus is +EV whatever the result.

| Market | Bets | ROI | Mean CLV |
|---|---|---|---|
| Total | 428 | −11.7% | +1.6 pp |
| Spread | 329 | +6.7% | +3.1 pp |
| Moneyline | 310 | −2.8% | +0.5 pp |
| Player prop | 36 | +5.6% | +5.5 pp |
| Team total | 13 | −44.3% | +4.6 pp |

What the data changed: Kalshi basketball moneylines were disabled after losing $517 over 61 bets while keeping only about 16% of their placement edge by the close; soccer moneylines were disabled on both venues, and other soccer markets limited to 14 leagues; the haircut above was fitted by `analysis/estimate_bias.py` and replayed over every past bet with `analysis/backtest_haircut.py` before it was turned on.

Every number here recomputes from the raw log with `python -m analysis.summarize_results` (standard library only). [`1000BetsTracked/`](1000BetsTracked/) holds every placement, closing-line capture and settlement, each with the venue's market ID, so any bet can be checked against Kalshi's or Polymarket's public price history.

## Limitations

- Paper fills are simulated against the quoted ladder. Real fill rates, queue position and slippage are untested; the post-fill re-check was added after this period.
- All edge is measured against Pinnacle. If Pinnacle is wrong in the same direction, the engine cannot see it.
- Seven weeks of data, 52% of it baseball. Differences between sports and market types are not statistically distinguishable yet.
- Depth at the quoted edge is thin; the average fill was about $30.

## Running it

Requires Python 3.12+, [uv](https://docs.astral.sh/uv/) and a C++17 compiler (the pricing core is built from source on install). The Pinnacle poller needs `PINNACLE_API_KEY`, the guest-API key that pinnacle.com's own web app sends in its `X-API-Key` header. Kalshi and Polymarket market data are public; their API keys are only needed for real-money trading, which is off by default (`REAL_TRADING_ENABLED` in `pmev/config.py`).

```bash
uv sync                                     # installs deps and builds the C++ core
uv run pytest                               # Python tests, including C++/Python parity
uv run python -m analysis.summarize_results # reproduce the Results tables
uv run python -m analysis.plot_results      # redraw docs/figures/

cp .env.example .env                        # set PINNACLE_API_KEY
set -a; . ./.env; set +a
uv run python -m pmev.pollers.pinnacle      # each in its own shell
uv run python -m pmev.pollers.kalshi
uv run python -m pmev.pollers.polymarket
uv run python -m pmev.dashboard             # http://127.0.0.1:5055
```

After editing `cpp/`, rebuild with `uv sync --reinstall-package pmev`. The C++ unit tests build separately and download GoogleTest: `cmake -S . -B build -DPMEV_BUILD_TESTS=ON && cmake --build build && ctest --test-dir build`. To run the four services unattended, use the systemd units in `deploy/systemd/` (Linux, provisioned by `deploy/setup.sh`) or `deploy/launchd/install.sh` (macOS, expects the repo's `.venv` from `uv sync`).

Code is in `pmev/` (pollers, matching, engine, execution, venue adapters, dashboard), the C++ core in `cpp/`, analysis scripts in `analysis/`, and all tunables in `pmev/config.py`.
