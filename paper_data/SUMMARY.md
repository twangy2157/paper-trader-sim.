# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T01:50:33Z. Bankroll cash (research-selected trades): 359.2546102404776. Open positions: 15. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 34 | 29% | -18.7% | -40 to 2 | -641 |
| momentum, not picked | 5961 | 14% | -60.4% | -62 to -59 | -360547 |
| all momentum | 5995 | 14% | -60.2% | -62 to -59 | -361188 |
| control | 6665 | 7% | -19.1% | -20 to -18 | -127880 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 209 | 25% | -40.3% | -48 to -33 | -8431 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5974, 14%) | -19% (6665, 7%) | -14% (67, 25%) | -40% (209, 25%) |
| wide_sl50_tp100 | -60% (5974, 15%) | -19% (6665, 7%) | -12% (67, 30%) | -40% (209, 25%) |
| sl30_tp50 | -63% (5974, 15%) | -19% (6665, 8%) | -17% (67, 33%) | -41% (209, 25%) |
| sl50_tp50 | -63% (5974, 17%) | -19% (6665, 8%) | -16% (67, 37%) | -41% (209, 26%) |
| no_stop_tp100 | -60% (5974, 15%) | -19% (6665, 7%) | -13% (67, 30%) | -41% (209, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 171981. Outcomes:

- missed_window: 107212
- low_liquidity: 32042
- proven_liquidity_gone: 14944
- no_momentum: 6716
- research_failed: 5967
- simulated failed buy: 2319
- proven_low_volume: 2142
- proven_price_collapsed_or_parabolic: 226
- proven: 211
- proven_no_uptrend: 101
- dip: 67
- research_passed: 34

Warning: 1404 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
