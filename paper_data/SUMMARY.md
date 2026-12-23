# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T15:29:35Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6373 | 14% | -59.8% | -61 to -58 | -381573 |
| all momentum | 6409 | 14% | -59.6% | -61 to -58 | -382265 |
| control | 7142 | 7% | -18.9% | -20 to -18 | -135479 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6388, 14%) | -19% (7142, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6388, 15%) | -19% (7142, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6388, 16%) | -19% (7142, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6388, 17%) | -19% (7142, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -59% (6388, 15%) | -19% (7142, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 184213. Outcomes:

- missed_window: 113913
- low_liquidity: 34969
- proven_liquidity_gone: 16329
- no_momentum: 7192
- research_failed: 6384
- simulated failed buy: 2479
- proven_low_volume: 2262
- proven_price_collapsed_or_parabolic: 242
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1499 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
