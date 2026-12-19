# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T17:04:15Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 13. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5920 | 14% | -60.5% | -62 to -59 | -358942 |
| all momentum | 5953 | 14% | -60.3% | -62 to -59 | -359549 |
| control | 6613 | 7% | -19.1% | -20 to -18 | -127020 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 208 | 25% | -40.6% | -48 to -34 | -8461 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5932, 14%) | -19% (6613, 7%) | -14% (67, 25%) | -41% (208, 25%) |
| wide_sl50_tp100 | -60% (5932, 15%) | -19% (6613, 7%) | -12% (67, 30%) | -41% (208, 25%) |
| sl30_tp50 | -63% (5932, 15%) | -19% (6613, 8%) | -17% (67, 33%) | -41% (208, 25%) |
| sl50_tp50 | -63% (5932, 17%) | -19% (6613, 8%) | -16% (67, 37%) | -41% (208, 25%) |
| no_stop_tp100 | -60% (5932, 15%) | -19% (6613, 7%) | -13% (67, 30%) | -41% (208, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 171001. Outcomes:

- missed_window: 106721
- low_liquidity: 31788
- proven_liquidity_gone: 14834
- no_momentum: 6660
- research_failed: 5930
- simulated failed buy: 2307
- proven_low_volume: 2130
- proven_price_collapsed_or_parabolic: 224
- proven: 208
- proven_no_uptrend: 99
- dip: 67
- research_passed: 33

Warning: 1395 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
