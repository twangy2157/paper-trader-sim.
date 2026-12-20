# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T22:57:42Z. Bankroll cash (research-selected trades): 253.50631581004126. Open positions: 20. Pools on watchlist: 64.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6064 | 14% | -60.3% | -62 to -59 | -366046 |
| all momentum | 6099 | 14% | -60.0% | -62 to -58 | -366693 |
| control | 6803 | 7% | -19.1% | -20 to -18 | -130206 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 215 | 25% | -40.8% | -48 to -34 | -8792 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6078, 14%) | -19% (6803, 7%) | -14% (67, 25%) | -41% (215, 25%) |
| wide_sl50_tp100 | -60% (6078, 15%) | -19% (6803, 7%) | -12% (67, 30%) | -41% (215, 26%) |
| sl30_tp50 | -63% (6078, 15%) | -19% (6803, 8%) | -17% (67, 33%) | -41% (215, 26%) |
| sl50_tp50 | -63% (6078, 17%) | -19% (6803, 8%) | -16% (67, 37%) | -42% (215, 26%) |
| no_stop_tp100 | -60% (6078, 15%) | -19% (6803, 7%) | -13% (67, 30%) | -41% (215, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 175095. Outcomes:

- missed_window: 108922
- low_liquidity: 32733
- proven_liquidity_gone: 15320
- no_momentum: 6854
- research_failed: 6076
- simulated failed buy: 2366
- proven_low_volume: 2171
- proven_price_collapsed_or_parabolic: 233
- proven: 215
- proven_no_uptrend: 102
- dip: 67
- research_passed: 36

Warning: 1429 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
