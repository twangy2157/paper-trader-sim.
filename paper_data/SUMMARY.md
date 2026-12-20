# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T08:11:55Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 22. Pools on watchlist: 52.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 5994 | 14% | -60.4% | -62 to -59 | -362765 |
| all momentum | 6029 | 14% | -60.2% | -62 to -59 | -363411 |
| control | 6707 | 7% | -19.1% | -20 to -18 | -128392 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 211 | 26% | -39.7% | -47 to -32 | -8392 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6008, 14%) | -19% (6707, 7%) | -14% (67, 25%) | -40% (211, 26%) |
| wide_sl50_tp100 | -60% (6008, 15%) | -19% (6707, 7%) | -12% (67, 30%) | -40% (211, 26%) |
| sl30_tp50 | -63% (6008, 15%) | -19% (6707, 8%) | -17% (67, 33%) | -40% (211, 26%) |
| sl50_tp50 | -63% (6008, 17%) | -19% (6707, 8%) | -16% (67, 37%) | -40% (211, 27%) |
| no_stop_tp100 | -60% (6008, 15%) | -19% (6707, 7%) | -13% (67, 30%) | -40% (211, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 172894. Outcomes:

- missed_window: 107659
- low_liquidity: 32261
- proven_liquidity_gone: 15071
- no_momentum: 6761
- research_failed: 6005
- simulated failed buy: 2334
- proven_low_volume: 2158
- proven_price_collapsed_or_parabolic: 230
- proven: 212
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1409 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
