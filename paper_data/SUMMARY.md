# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T01:25:41Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 22. Pools on watchlist: 61.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6085 | 14% | -60.3% | -62 to -59 | -367237 |
| all momentum | 6121 | 14% | -60.0% | -62 to -58 | -367928 |
| control | 6821 | 7% | -19.1% | -20 to -18 | -130674 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 215 | 25% | -40.8% | -48 to -34 | -8792 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6100, 14%) | -19% (6821, 7%) | -14% (67, 25%) | -41% (215, 25%) |
| wide_sl50_tp100 | -60% (6100, 15%) | -19% (6821, 7%) | -12% (67, 30%) | -41% (215, 26%) |
| sl30_tp50 | -63% (6100, 15%) | -19% (6821, 8%) | -17% (67, 33%) | -41% (215, 26%) |
| sl50_tp50 | -63% (6100, 17%) | -19% (6821, 8%) | -16% (67, 37%) | -42% (215, 26%) |
| no_stop_tp100 | -60% (6100, 15%) | -19% (6821, 7%) | -13% (67, 30%) | -41% (215, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 175642. Outcomes:

- missed_window: 109220
- low_liquidity: 32872
- proven_liquidity_gone: 15374
- no_momentum: 6874
- research_failed: 6096
- simulated failed buy: 2374
- proven_low_volume: 2175
- proven_price_collapsed_or_parabolic: 234
- proven: 217
- proven_no_uptrend: 103
- dip: 67
- research_passed: 36

Warning: 1434 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
