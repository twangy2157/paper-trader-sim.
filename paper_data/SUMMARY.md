# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T21:43:21Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 8. Pools on watchlist: 85.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6061 | 14% | -60.3% | -62 to -59 | -366023 |
| all momentum | 6096 | 14% | -60.1% | -62 to -59 | -366670 |
| control | 6797 | 7% | -19.0% | -20 to -18 | -130062 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 215 | 25% | -40.8% | -48 to -34 | -8792 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6075, 14%) | -19% (6797, 7%) | -14% (67, 25%) | -41% (215, 25%) |
| wide_sl50_tp100 | -60% (6075, 15%) | -19% (6797, 7%) | -12% (67, 30%) | -41% (215, 26%) |
| sl30_tp50 | -63% (6075, 15%) | -19% (6797, 8%) | -17% (67, 33%) | -41% (215, 26%) |
| sl50_tp50 | -63% (6075, 17%) | -19% (6797, 8%) | -16% (67, 37%) | -42% (215, 26%) |
| no_stop_tp100 | -60% (6075, 15%) | -19% (6797, 7%) | -13% (67, 30%) | -41% (215, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 174781. Outcomes:

- missed_window: 108759
- low_liquidity: 32632
- proven_liquidity_gone: 15296
- no_momentum: 6846
- research_failed: 6064
- simulated failed buy: 2363
- proven_low_volume: 2170
- proven_price_collapsed_or_parabolic: 233
- proven: 215
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1426 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
