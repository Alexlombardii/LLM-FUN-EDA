# TODO

- [x] `uv add requests pandas ipykernel`
- [x] `fetch_data/fetch_historical_price.ipynb` — candleSnapshot, 1m, paginated. Ran for BTC/ETH.
- [x] Found: Hyperliquid 1m candles only retained ~1 week (15m ~50 days, 1h ~200 days, 4h/1d = full history). No 1yr 1m backfill possible from Hyperliquid directly.

## Two datasets, two purposes

**Binance (proxy, deep history)** — spot price, not perp, but free historical data via `data.binance.vision`, down to 1s resolution (archive goes back to ~2018 at 1s; further back at coarser intervals). For stats groundwork only.
- [x] `fetch_data/binance_history.py` port of `binance/binance-public-data`'s checksum-verified download+unzip logic → rebuilt as `fetch_data/binance_history.ipynb` (kept notebook-consistent with `fetch_historical_price.ipynb`)
- [x] Auto-discover each symbol's earliest available month (don't hardcode — SOL/XRP/BNB listed at different times, and interval availability differs too)
- [x] First full run at `INTERVAL = "1s"` crashed after 25min with nothing written — root cause: whole-symbol-in-RAM before a single `to_csv` (BTC alone is ~250M rows at 1s). Fixed: stream one file per (symbol, month) to `data/binance_spot_1s/{coin}/{year}-{month:02d}.csv`, write-then-clear per month, resume-check is a free file-exists check instead of reading prior data back in
- [ ] Run it again with the streaming version: pulls BTC/ETH/SOL/XRP/BNB at `INTERVAL = "1s"` (finest resolution available; other intervals are a one-line swap)
- [ ] Note for later: switch per-month CSVs to Parquet once the pipeline itself is trusted — smaller on disk and no re-parsing text on read, but not directly viewable in a plain editor (needs `pd.read_parquet`/duckdb/an extension), which is why we're staying on CSV for now while still debugging
- [ ] Note for later: expand coin list to top-volume Hyperliquid perps, once this mechanism is proven
- [ ] EDA: ADF stationarity test, autocorrelation/differencing, PCA across coins, autoregression/mean-reversion tests

**Hyperliquid (real, live-accumulated)** — perp price, matches the live pipeline venue, but only ~1wk retained at 1m — must catch it daily or lose it.
- [ ] Turn `fetch_historical_price.ipynb` into `fetch_data/backfill_hyperliquid.py`: pull full available window per coin → dedupe by timestamp against `data/hyperliquid_perp_1m/{coin}_1m.csv` → upsert → sort → write
- [ ] Add a post-run gap check (timestamp deltas > 1min → warn loudly) — true zero-loss isn't guaranteed if the machine is off for a full week, so a real loss should at least be visible
- [ ] Check/enable systemd in WSL (`/etc/wsl.conf`), write a systemd timer unit (`OnCalendar=`, `Persistent=true`) instead of a crontab entry — `Persistent=true` catches up a missed fire on next start, which plain cron can't do
- [ ] Pick interval (e.g. every 12h) as safety margin under the 1wk retention
- [ ] Test the catch-up behavior deliberately (stop the timer, simulate a missed fire, confirm it backfills on restart)

## Once enough Hyperliquid history has accumulated

- [ ] `fetch_data/hn_news.py` — HN Algolia first (unlimited history, no rate limit), prove the mechanism
- [ ] `join.py` — for each news item, look up price at T, T+15m, T+1h, T+4h; compute returns
- [ ] Baseline: buy-and-hold SOL over the same window — compare against, not just eyeball raw returns
- [ ] EDA notebook/script — is there real signal?

**Parked:** comparing multiple news sources (MarketAux, paid options) — once price+HN mechanism is proven.
