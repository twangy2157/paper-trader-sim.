# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T03:48:55Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 20. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6304 | 14% | -60.0% | -61 to -58 | -378629 |
| all momentum | 6340 | 14% | -59.7% | -61 to -58 | -379320 |
| control | 7086 | 7% | -18.9% | -20 to -18 | -134859 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 225 | 25% | -40.8% | -48 to -33 | -9188 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6319, 14%) | -19% (7086, 7%) | -14% (67, 25%) | -41% (225, 25%) |
| wide_sl50_tp100 | -60% (6319, 15%) | -19% (7086, 7%) | -12% (67, 30%) | -41% (225, 25%) |
| sl30_tp50 | -63% (6319, 15%) | -19% (7086, 8%) | -17% (67, 33%) | -41% (225, 25%) |
| sl50_tp50 | -62% (6319, 17%) | -19% (7086, 8%) | -16% (67, 37%) | -42% (225, 26%) |
| no_stop_tp100 | -60% (6319, 15%) | -19% (7086, 8%) | -13% (67, 30%) | -41% (225, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 182320. Outcomes:

- missed_window: 112869
- low_liquidity: 34542
- proven_liquidity_gone: 16094
- no_momentum: 7139
- research_failed: 6314
- simulated failed buy: 2442
- proven_low_volume: 2241
- proven_price_collapsed_or_parabolic: 240
- proven: 226
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1476 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
