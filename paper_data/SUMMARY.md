# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T09:16:44Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 16. Pools on watchlist: 59.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6473 | 14% | -59.7% | -61 to -58 | -387159 |
| all momentum | 6509 | 14% | -59.5% | -61 to -58 | -387851 |
| control | 7230 | 7% | -18.8% | -20 to -18 | -136541 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9442 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6488, 14%) | -19% (7230, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6488, 15%) | -19% (7230, 8%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6488, 16%) | -19% (7230, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6488, 17%) | -19% (7230, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -59% (6488, 15%) | -19% (7230, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 187579. Outcomes:

- missed_window: 115886
- low_liquidity: 35745
- proven_liquidity_gone: 16697
- no_momentum: 7285
- research_failed: 6478
- simulated failed buy: 2505
- proven_low_volume: 2289
- proven_price_collapsed_or_parabolic: 247
- proven: 232
- proven_no_uptrend: 112
- dip: 67
- research_passed: 36

Warning: 1516 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
