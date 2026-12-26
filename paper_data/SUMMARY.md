# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T10:54:29Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 31. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6776 | 13% | -59.0% | -61 to -58 | -400593 |
| all momentum | 6814 | 14% | -58.8% | -60 to -57 | -401361 |
| control | 7473 | 7% | -18.7% | -20 to -18 | -140368 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 250 | 26% | -41.3% | -48 to -34 | -10339 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6793, 14%) | -19% (7473, 7%) | -13% (68, 26%) | -41% (250, 26%) |
| wide_sl50_tp100 | -59% (6793, 15%) | -19% (7473, 8%) | -11% (68, 31%) | -42% (250, 26%) |
| sl30_tp50 | -62% (6793, 15%) | -19% (7473, 8%) | -16% (68, 34%) | -42% (250, 26%) |
| sl50_tp50 | -61% (6793, 17%) | -19% (7473, 8%) | -15% (68, 38%) | -42% (250, 27%) |
| no_stop_tp100 | -59% (6793, 15%) | -19% (7473, 8%) | -12% (68, 31%) | -42% (250, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196241. Outcomes:

- missed_window: 121386
- low_liquidity: 37336
- proven_liquidity_gone: 17499
- no_momentum: 7528
- research_failed: 6790
- simulated failed buy: 2586
- proven_low_volume: 2377
- proven_price_collapsed_or_parabolic: 259
- proven: 256
- proven_no_uptrend: 118
- dip: 68
- research_passed: 38

Warning: 1565 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
