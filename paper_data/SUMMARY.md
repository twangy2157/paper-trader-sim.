# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T07:28:47Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 11. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6327 | 14% | -59.9% | -61 to -58 | -379402 |
| all momentum | 6363 | 14% | -59.6% | -61 to -58 | -380094 |
| control | 7105 | 7% | -18.9% | -20 to -18 | -135147 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 228 | 25% | -40.1% | -47 to -33 | -9168 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6342, 14%) | -19% (7105, 7%) | -14% (67, 25%) | -40% (228, 25%) |
| wide_sl50_tp100 | -60% (6342, 15%) | -19% (7105, 7%) | -12% (67, 30%) | -41% (228, 26%) |
| sl30_tp50 | -62% (6342, 16%) | -19% (7105, 8%) | -17% (67, 33%) | -40% (228, 26%) |
| sl50_tp50 | -62% (6342, 17%) | -19% (7105, 8%) | -16% (67, 37%) | -41% (228, 26%) |
| no_stop_tp100 | -60% (6342, 15%) | -19% (7105, 8%) | -13% (67, 30%) | -41% (228, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 182827. Outcomes:

- missed_window: 113128
- low_liquidity: 34662
- proven_liquidity_gone: 16167
- no_momentum: 7154
- research_failed: 6332
- simulated failed buy: 2451
- proven_low_volume: 2250
- proven_price_collapsed_or_parabolic: 241
- proven: 229
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1481 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
