# LLM-Fun EDA

**Problem:** does Bitcoin news actually predict price moves? We don't know yet.

**Solution:** backfill a year of historical BTC/ETH/SOL/XRP/BNB price data +
historical news, join them by timestamp, label each news item against the
price move that followed it. If there's real signal, it'll show up in this
data before we ever risk building a live trading model on it.

**Plan:**
1. Pull historical price (Hyperliquid, paginated, ~1 year, 5 coins)
2. Pull historical news (source TBD — HN first, others once price backfill is proven)
3. Join + label
4. EDA — is there a real signal, above buy-and-hold baseline?

**Layout:**
- `fetch_data/` — scripts that call Hyperliquid/news APIs and save results
- `data/` — the saved parquet/csv files, no code here
- `eda/` — notebooks that read from `data/`
- `models/` — open-weight model files + training scripts, later

Related: `../LLM-Fun` (Rust live ingestion pipeline, separate repo, no shared code).
