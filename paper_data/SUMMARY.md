# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T23:11:54Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 23. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5941 | 14% | -60.5% | -62 to -59 | -359705 |
| all momentum | 5974 | 14% | -60.2% | -62 to -59 | -360312 |
| control | 6632 | 7% | -19.1% | -20 to -18 | -127371 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 209 | 25% | -40.3% | -48 to -33 | -8431 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5953, 14%) | -19% (6632, 7%) | -14% (67, 25%) | -40% (209, 25%) |
| wide_sl50_tp100 | -60% (5953, 15%) | -19% (6632, 7%) | -12% (67, 30%) | -40% (209, 25%) |
| sl30_tp50 | -63% (5953, 15%) | -19% (6632, 8%) | -17% (67, 33%) | -41% (209, 25%) |
| sl50_tp50 | -63% (5953, 17%) | -19% (6632, 8%) | -16% (67, 37%) | -41% (209, 26%) |
| no_stop_tp100 | -60% (5953, 15%) | -19% (6632, 7%) | -13% (67, 30%) | -41% (209, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 171500. Outcomes:

- missed_window: 106979
- low_liquidity: 31915
- proven_liquidity_gone: 14882
- no_momentum: 6691
- research_failed: 5949
- simulated failed buy: 2314
- proven_low_volume: 2136
- proven_price_collapsed_or_parabolic: 225
- proven: 209
- proven_no_uptrend: 100
- dip: 67
- research_passed: 33

Warning: 1401 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
