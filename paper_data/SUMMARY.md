# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T01:39:59Z. Bankroll cash (research-selected trades): 293.2470205887738. Open positions: 20. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5960 | 14% | -60.4% | -62 to -59 | -360447 |
| all momentum | 5993 | 14% | -60.2% | -62 to -59 | -361054 |
| control | 6661 | 7% | -19.1% | -20 to -18 | -127776 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 209 | 25% | -40.3% | -48 to -33 | -8431 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5972, 14%) | -19% (6661, 7%) | -14% (67, 25%) | -40% (209, 25%) |
| wide_sl50_tp100 | -60% (5972, 15%) | -19% (6661, 7%) | -12% (67, 30%) | -40% (209, 25%) |
| sl30_tp50 | -63% (5972, 15%) | -19% (6661, 8%) | -17% (67, 33%) | -41% (209, 25%) |
| sl50_tp50 | -63% (5972, 17%) | -19% (6661, 8%) | -16% (67, 37%) | -41% (209, 26%) |
| no_stop_tp100 | -60% (5972, 15%) | -19% (6661, 7%) | -13% (67, 30%) | -41% (209, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 171950. Outcomes:

- missed_window: 107192
- low_liquidity: 32036
- proven_liquidity_gone: 14942
- no_momentum: 6716
- research_failed: 5966
- simulated failed buy: 2319
- proven_low_volume: 2141
- proven_price_collapsed_or_parabolic: 226
- proven: 211
- proven_no_uptrend: 100
- dip: 67
- research_passed: 34

Warning: 1404 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
