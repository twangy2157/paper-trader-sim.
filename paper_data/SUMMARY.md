# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T23:39:40Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 10. Pools on watchlist: 21.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6411 | 14% | -59.8% | -61 to -58 | -384142 |
| all momentum | 6447 | 14% | -59.6% | -61 to -58 | -384834 |
| control | 7176 | 7% | -18.9% | -20 to -18 | -136126 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6426, 14%) | -19% (7176, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6426, 15%) | -19% (7176, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6426, 16%) | -19% (7176, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6426, 17%) | -19% (7176, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -60% (6426, 15%) | -19% (7176, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 185596. Outcomes:

- missed_window: 114808
- low_liquidity: 35232
- proven_liquidity_gone: 16473
- no_momentum: 7224
- research_failed: 6417
- simulated failed buy: 2484
- proven_low_volume: 2271
- proven_price_collapsed_or_parabolic: 244
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1502 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
