# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T11:57:39Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 12. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5883 | 14% | -60.6% | -62 to -59 | -356779 |
| all momentum | 5916 | 14% | -60.3% | -62 to -59 | -357385 |
| control | 6577 | 7% | -19.1% | -20 to -18 | -126150 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 207 | 25% | -40.3% | -48 to -33 | -8361 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5895, 14%) | -19% (6577, 7%) | -14% (66, 26%) | -40% (207, 25%) |
| wide_sl50_tp100 | -60% (5895, 15%) | -19% (6577, 7%) | -12% (66, 30%) | -41% (207, 25%) |
| sl30_tp50 | -63% (5895, 15%) | -19% (6577, 8%) | -17% (66, 33%) | -41% (207, 25%) |
| sl50_tp50 | -63% (5895, 17%) | -19% (6577, 8%) | -16% (66, 38%) | -41% (207, 26%) |
| no_stop_tp100 | -60% (5895, 15%) | -19% (6577, 7%) | -13% (66, 30%) | -41% (207, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 169987. Outcomes:

- missed_window: 106206
- low_liquidity: 31539
- proven_liquidity_gone: 14690
- no_momentum: 6628
- research_failed: 5887
- simulated failed buy: 2287
- proven_low_volume: 2120
- proven_price_collapsed_or_parabolic: 224
- proven: 208
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1387 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
