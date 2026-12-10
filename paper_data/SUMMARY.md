# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T19:22:31Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 14. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5114 | 13% | -61.7% | -63 to -60 | -315952 |
| all momentum | 5144 | 13% | -61.5% | -63 to -60 | -316640 |
| control | 5889 | 7% | -19.5% | -20 to -18 | -115167 |
| dip buy | 59 | 27% | -14.0% | -29 to 0 | -829 |
| proven pools | 178 | 26% | -39.1% | -46 to -31 | -6974 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5123, 13%) | -19% (5889, 7%) | -14% (59, 27%) | -39% (178, 26%) |
| wide_sl50_tp100 | -61% (5123, 15%) | -20% (5889, 7%) | -14% (59, 31%) | -39% (178, 26%) |
| sl30_tp50 | -64% (5123, 15%) | -20% (5889, 8%) | -16% (59, 36%) | -39% (178, 26%) |
| sl50_tp50 | -64% (5123, 17%) | -20% (5889, 8%) | -17% (59, 39%) | -39% (178, 27%) |
| no_stop_tp100 | -61% (5123, 15%) | -20% (5889, 7%) | -15% (59, 31%) | -39% (178, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 152238. Outcomes:

- missed_window: 96059
- low_liquidity: 27628
- proven_liquidity_gone: 12951
- no_momentum: 5938
- research_failed: 5120
- simulated failed buy: 2036
- proven_low_volume: 1937
- proven_price_collapsed_or_parabolic: 210
- proven: 181
- proven_no_uptrend: 89
- dip: 59
- research_passed: 30

Warning: 1258 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
