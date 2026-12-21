# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T00:54:00Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 18. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6082 | 14% | -60.3% | -62 to -59 | -367122 |
| all momentum | 6118 | 14% | -60.0% | -62 to -58 | -367813 |
| control | 6814 | 7% | -19.1% | -20 to -18 | -130526 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 215 | 25% | -40.8% | -48 to -34 | -8792 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6097, 14%) | -19% (6814, 7%) | -14% (67, 25%) | -41% (215, 25%) |
| wide_sl50_tp100 | -60% (6097, 15%) | -19% (6814, 7%) | -12% (67, 30%) | -41% (215, 26%) |
| sl30_tp50 | -63% (6097, 15%) | -19% (6814, 8%) | -17% (67, 33%) | -41% (215, 26%) |
| sl50_tp50 | -63% (6097, 17%) | -19% (6814, 8%) | -16% (67, 37%) | -42% (215, 26%) |
| no_stop_tp100 | -60% (6097, 15%) | -19% (6814, 7%) | -13% (67, 30%) | -41% (215, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 175538. Outcomes:

- missed_window: 109167
- low_liquidity: 32838
- proven_liquidity_gone: 15372
- no_momentum: 6867
- research_failed: 6089
- simulated failed buy: 2373
- proven_low_volume: 2175
- proven_price_collapsed_or_parabolic: 234
- proven: 217
- proven_no_uptrend: 103
- dip: 67
- research_passed: 36

Warning: 1432 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
