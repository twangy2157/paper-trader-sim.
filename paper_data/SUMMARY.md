# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T07:50:25Z. Bankroll cash (research-selected trades): 259.2546102404776. Open positions: 23. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 34 | 29% | -18.7% | -40 to 2 | -641 |
| momentum, not picked | 5989 | 14% | -60.4% | -62 to -59 | -362424 |
| all momentum | 6023 | 14% | -60.2% | -62 to -59 | -363065 |
| control | 6704 | 7% | -19.0% | -20 to -18 | -128305 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 211 | 26% | -39.7% | -47 to -32 | -8392 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6002, 14%) | -19% (6704, 7%) | -14% (67, 25%) | -40% (211, 26%) |
| wide_sl50_tp100 | -60% (6002, 15%) | -19% (6704, 7%) | -12% (67, 30%) | -40% (211, 26%) |
| sl30_tp50 | -63% (6002, 15%) | -19% (6704, 8%) | -17% (67, 33%) | -40% (211, 26%) |
| sl50_tp50 | -63% (6002, 17%) | -19% (6704, 8%) | -16% (67, 37%) | -40% (211, 27%) |
| no_stop_tp100 | -60% (6002, 15%) | -19% (6704, 7%) | -13% (67, 30%) | -40% (211, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 172831. Outcomes:

- missed_window: 107628
- low_liquidity: 32249
- proven_liquidity_gone: 15059
- no_momentum: 6757
- research_failed: 6001
- simulated failed buy: 2334
- proven_low_volume: 2158
- proven_price_collapsed_or_parabolic: 230
- proven: 212
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1409 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
