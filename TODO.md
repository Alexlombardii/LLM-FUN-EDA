# TODO

- [x] `uv add requests pandas ipykernel`
- [x] `fetch_data/fetch_historical_price.ipynb` — candleSnapshot, 1m, paginated. Ran for BTC/ETH.
- [x] Found: Hyperliquid 1m candles only retained ~1 week (15m ~50 days, 1h ~200 days, 4h/1d = full history). No 1yr 1m backfill possible from Hyperliquid directly.

## Two datasets, two purposes

**Binance (proxy, deep history)** — spot price, not perp, but free 1m data back to 2017 via `data.binance.vision`. For stats groundwork only.
- [ ] `fetch_data/binance_history.py` — download+unzip monthly 1m klines for BTC/ETH/SOL/XRP/BNB (USDT pairs) → `data/binance/{coin}_1m.csv`
- [ ] EDA: ADF stationarity test, autocorrelation/differencing, PCA across coins, autoregression/mean-reversion tests

**Hyperliquid (real, live-accumulated)** — perp price, matches the live pipeline venue, but only ~1wk retained at 1m — must catch it daily or lose it.
- [ ] Turn `fetch_historical_price.ipynb` into a daily append job: pull latest window, **dedupe against existing `data/hyperliquid/{coin}_1m.csv` before appending** (retention window overlaps prior pulls)
- [ ] Decide how "run daily" actually executes (cron vs manual)

## Once enough Hyperliquid history has accumulated

- [ ] `fetch_data/hn_news.py` — HN Algolia first (unlimited history, no rate limit), prove the mechanism
- [ ] `join.py` — for each news item, look up price at T, T+15m, T+1h, T+4h; compute returns
- [ ] Baseline: buy-and-hold SOL over the same window — compare against, not just eyeball raw returns
- [ ] EDA notebook/script — is there real signal?

**Parked:** comparing multiple news sources (MarketAux, paid options) — once price+HN mechanism is proven.
