# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T13:58:40Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 7. Pools on watchlist: 53.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6492 | 14% | -59.7% | -61 to -58 | -388299 |
| all momentum | 6528 | 14% | -59.5% | -61 to -58 | -388991 |
| control | 7258 | 7% | -18.8% | -20 to -18 | -137023 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 233 | 25% | -40.9% | -48 to -34 | -9543 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6507, 14%) | -19% (7258, 7%) | -14% (67, 25%) | -41% (233, 25%) |
| wide_sl50_tp100 | -59% (6507, 15%) | -19% (7258, 8%) | -12% (67, 30%) | -41% (233, 25%) |
| sl30_tp50 | -62% (6507, 16%) | -19% (7258, 8%) | -17% (67, 33%) | -41% (233, 26%) |
| sl50_tp50 | -62% (6507, 17%) | -19% (7258, 8%) | -16% (67, 37%) | -41% (233, 27%) |
| no_stop_tp100 | -59% (6507, 15%) | -19% (7258, 8%) | -13% (67, 30%) | -42% (233, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 188245. Outcomes:

- missed_window: 116308
- low_liquidity: 35875
- proven_liquidity_gone: 16764
- no_momentum: 7304
- research_failed: 6496
- simulated failed buy: 2509
- proven_low_volume: 2292
- proven_price_collapsed_or_parabolic: 248
- proven: 234
- proven_no_uptrend: 112
- dip: 67
- research_passed: 36

Warning: 1519 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
