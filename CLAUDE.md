# CLAUDE.md

Python side of the LLM-Fun Bitcoin trading-signal project. Separate repo, no
shared code with the Rust ingestion pipeline — pulls Hyperliquid data
independently via REST.

## Problem
Does BTC news actually predict price moves? Unknown — need labeled
(news, price-reaction) data to find out before ever building a live model.

## Solution
Backfill historical price (Hyperliquid `candleSnapshot`) + historical news,
join by timestamp, label news against forward returns. EDA on the result
tells us if signal exists.

## Stack
`uv`, `pandas`, `requests`. No async needed — one-off batch pulls, not a live
service.

## Layout
- `backfill_price.py` — pulls/paginates Hyperliquid candles per coin
- `backfill_news.py` — pulls historical news (source TBD)
- `join.py` — labels news against forward price returns
- data lands in `data/` as parquet/csv

See `TODO.md` for current plan, `../LLM-Fun/data.md` for field definitions
(Hyperliquid trade/funding schema).
