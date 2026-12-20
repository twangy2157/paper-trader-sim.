# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T04:57:56Z. Bankroll cash (research-selected trades): 359.2546102404776. Open positions: 10. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 34 | 29% | -18.7% | -40 to 2 | -641 |
| momentum, not picked | 5971 | 14% | -60.4% | -62 to -59 | -361154 |
| all momentum | 6005 | 14% | -60.2% | -62 to -59 | -361795 |
| control | 6679 | 7% | -19.1% | -20 to -18 | -127940 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 211 | 26% | -39.7% | -47 to -32 | -8392 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5984, 14%) | -19% (6679, 7%) | -14% (67, 25%) | -40% (211, 26%) |
| wide_sl50_tp100 | -60% (5984, 15%) | -19% (6679, 7%) | -12% (67, 30%) | -40% (211, 26%) |
| sl30_tp50 | -63% (5984, 15%) | -19% (6679, 8%) | -17% (67, 33%) | -40% (211, 26%) |
| sl50_tp50 | -63% (5984, 17%) | -19% (6679, 8%) | -16% (67, 37%) | -40% (211, 27%) |
| no_stop_tp100 | -60% (5984, 15%) | -19% (6679, 7%) | -13% (67, 30%) | -40% (211, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 172297. Outcomes:

- missed_window: 107403
- low_liquidity: 32096
- proven_liquidity_gone: 14981
- no_momentum: 6729
- research_failed: 5975
- simulated failed buy: 2324
- proven_low_volume: 2147
- proven_price_collapsed_or_parabolic: 229
- proven: 211
- proven_no_uptrend: 101
- dip: 67
- research_passed: 34

Warning: 1405 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
