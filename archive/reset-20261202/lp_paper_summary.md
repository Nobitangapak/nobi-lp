# Paper LP summary (virtual, no real funds)
Updated 2026-11-10 05:35:34 WIB

Closed trades: 38 | wins: 0 | win rate: 0% | net: -0.80151 SOL

| Strategy | Trades | Win rate | Net SOL |
|---|---|---|---|
| bidask-retrace | 38 | 0% | -0.80151 |

## Open
- bidask-retrace BTC-SOL since 2026-11-10 03:56:09 WIB, range -30.7%, now -1.0%
- bidask-retrace Pepetide-SOL since 2026-11-10 05:01:16 WIB, range -28.3%, now -1.49%

## Model limits
- Value = DLMM bin math on pool_price (SOL per token); bid-ask weights rise linearly toward the lower edge; no intra-bin detail.
- Fees = 50% x pool 30m fees x (5/30) x my liquidity within +-1 bin / (active TVL + mine). Rough; real share depends on bin distribution.
- 1% round-trip cost (swap+slippage+priority); rent assumed refunded. 5-min polling: real exits can fill worse (gaps, rugs).
- Screen data from Meteora pool-discovery API (undocumented). Not financial advice.
