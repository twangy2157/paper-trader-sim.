# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T03:39:41Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 20. Pools on watchlist: 59.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6444 | 14% | -59.8% | -61 to -58 | -386022 |
| all momentum | 6480 | 14% | -59.6% | -61 to -58 | -386713 |
| control | 7196 | 7% | -18.9% | -20 to -18 | -136401 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6459, 14%) | -19% (7196, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6459, 15%) | -19% (7196, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6459, 16%) | -19% (7196, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6459, 17%) | -19% (7196, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -59% (6459, 15%) | -19% (7196, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 186401. Outcomes:

- missed_window: 115179
- low_liquidity: 35495
- proven_liquidity_gone: 16563
- no_momentum: 7249
- research_failed: 6453
- simulated failed buy: 2493
- proven_low_volume: 2278
- proven_price_collapsed_or_parabolic: 246
- proven: 232
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1507 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
