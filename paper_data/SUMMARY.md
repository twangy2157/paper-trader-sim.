# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T23:40:13Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 15. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6073 | 14% | -60.2% | -62 to -59 | -366415 |
| all momentum | 6109 | 14% | -60.0% | -62 to -58 | -367106 |
| control | 6808 | 7% | -19.1% | -20 to -18 | -130332 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 215 | 25% | -40.8% | -48 to -34 | -8792 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6088, 14%) | -19% (6808, 7%) | -14% (67, 25%) | -41% (215, 25%) |
| wide_sl50_tp100 | -60% (6088, 15%) | -19% (6808, 7%) | -12% (67, 30%) | -41% (215, 26%) |
| sl30_tp50 | -63% (6088, 15%) | -19% (6808, 8%) | -17% (67, 33%) | -41% (215, 26%) |
| sl50_tp50 | -63% (6088, 17%) | -19% (6808, 8%) | -16% (67, 37%) | -42% (215, 26%) |
| no_stop_tp100 | -60% (6088, 15%) | -19% (6808, 7%) | -13% (67, 30%) | -41% (215, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 175294. Outcomes:

- missed_window: 109053
- low_liquidity: 32777
- proven_liquidity_gone: 15329
- no_momentum: 6857
- research_failed: 6081
- simulated failed buy: 2370
- proven_low_volume: 2172
- proven_price_collapsed_or_parabolic: 233
- proven: 217
- proven_no_uptrend: 102
- dip: 67
- research_passed: 36

Warning: 1432 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
