# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-22T02:47:11Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 16. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6199 | 14% | -60.1% | -62 to -58 | -373130 |
| all momentum | 6235 | 14% | -59.9% | -61 to -58 | -373821 |
| control | 6968 | 7% | -19.0% | -20 to -18 | -132875 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 223 | 25% | -40.9% | -48 to -34 | -9149 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6214, 14%) | -19% (6968, 7%) | -14% (67, 25%) | -41% (223, 25%) |
| wide_sl50_tp100 | -60% (6214, 15%) | -19% (6968, 7%) | -12% (67, 30%) | -41% (223, 26%) |
| sl30_tp50 | -63% (6214, 15%) | -19% (6968, 8%) | -17% (67, 33%) | -41% (223, 26%) |
| sl50_tp50 | -62% (6214, 17%) | -19% (6968, 8%) | -16% (67, 37%) | -42% (223, 26%) |
| no_stop_tp100 | -60% (6214, 15%) | -19% (6968, 8%) | -13% (67, 30%) | -41% (223, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 178996. Outcomes:

- missed_window: 110944
- low_liquidity: 33766
- proven_liquidity_gone: 15775
- no_momentum: 7022
- research_failed: 6205
- simulated failed buy: 2412
- proven_low_volume: 2204
- proven_price_collapsed_or_parabolic: 237
- proven: 223
- proven_no_uptrend: 105
- dip: 67
- research_passed: 36

Warning: 1453 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
