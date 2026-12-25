# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T11:02:53Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 10. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6612 | 14% | -59.6% | -61 to -58 | -394623 |
| all momentum | 6648 | 14% | -59.4% | -61 to -58 | -395315 |
| control | 7343 | 7% | -18.8% | -20 to -18 | -138553 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 241 | 25% | -41.3% | -48 to -35 | -9975 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6627, 14%) | -19% (7343, 7%) | -13% (68, 26%) | -41% (241, 25%) |
| wide_sl50_tp100 | -59% (6627, 15%) | -19% (7343, 8%) | -11% (68, 31%) | -42% (241, 25%) |
| sl30_tp50 | -62% (6627, 15%) | -19% (7343, 8%) | -16% (68, 34%) | -42% (241, 26%) |
| sl50_tp50 | -62% (6627, 17%) | -19% (7343, 8%) | -15% (68, 38%) | -42% (241, 27%) |
| no_stop_tp100 | -59% (6627, 15%) | -19% (7343, 8%) | -12% (68, 31%) | -42% (241, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 192397. Outcomes:

- missed_window: 119127
- low_liquidity: 36586
- proven_liquidity_gone: 17111
- no_momentum: 7393
- research_failed: 6616
- simulated failed buy: 2537
- proven_low_volume: 2314
- proven_price_collapsed_or_parabolic: 254
- proven: 241
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1536 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
