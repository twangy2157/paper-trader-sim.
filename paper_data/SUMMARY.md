# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T09:07:29Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 26. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5864 | 14% | -60.5% | -62 to -59 | -355146 |
| all momentum | 5897 | 14% | -60.2% | -62 to -59 | -355753 |
| control | 6558 | 7% | -19.1% | -20 to -18 | -125947 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 206 | 24% | -41.0% | -49 to -34 | -8453 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5876, 14%) | -19% (6558, 7%) | -14% (66, 26%) | -41% (206, 24%) |
| wide_sl50_tp100 | -60% (5876, 15%) | -19% (6558, 7%) | -12% (66, 30%) | -41% (206, 25%) |
| sl30_tp50 | -63% (5876, 16%) | -19% (6558, 8%) | -17% (66, 33%) | -41% (206, 25%) |
| sl50_tp50 | -63% (5876, 17%) | -19% (6558, 8%) | -16% (66, 38%) | -42% (206, 25%) |
| no_stop_tp100 | -60% (5876, 15%) | -20% (6558, 7%) | -13% (66, 30%) | -41% (206, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 169647. Outcomes:

- missed_window: 105995
- low_liquidity: 31493
- proven_liquidity_gone: 14637
- no_momentum: 6611
- research_failed: 5880
- simulated failed buy: 2284
- proven_low_volume: 2118
- proven_price_collapsed_or_parabolic: 224
- proven: 207
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1385 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
