# TODO

- [ ] `uv add requests pandas`
- [ ] `backfill_price.py` — candleSnapshot for BTC, 15m interval, ~1yr, paginated (5000-candle cap → ~8 requests/coin)
- [ ] Verify XRP/BNB actually have ~1yr of history (just try the pull, empty result = no)
- [ ] Repeat price pull for ETH, SOL, XRP, BNB
- [ ] `backfill_news.py` — HN Algolia first (unlimited history, no rate limit), prove the mechanism
- [ ] `join.py` — for each news item, look up price at T, T+15m, T+1h, T+4h; compute returns
- [ ] Baseline: buy-and-hold SOL over the same window — compare against, not just eyeball raw returns
- [ ] EDA notebook/script — is there real signal?

**Parked:** comparing multiple news sources (MarketAux, paid options) — once price+HN mechanism is proven.
