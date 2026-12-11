# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-11T09:15:29Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 7. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5120 | 13% | -61.6% | -63 to -60 | -316012 |
| all momentum | 5150 | 13% | -61.4% | -63 to -60 | -316700 |
| control | 5893 | 7% | -19.5% | -20 to -19 | -115287 |
| dip buy | 59 | 27% | -14.0% | -29 to 0 | -829 |
| proven pools | 181 | 25% | -40.1% | -48 to -32 | -7274 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5129, 13%) | -19% (5893, 7%) | -14% (59, 27%) | -40% (181, 25%) |
| wide_sl50_tp100 | -61% (5129, 15%) | -20% (5893, 7%) | -14% (59, 31%) | -40% (181, 26%) |
| sl30_tp50 | -64% (5129, 15%) | -20% (5893, 8%) | -16% (59, 36%) | -40% (181, 26%) |
| sl50_tp50 | -64% (5129, 17%) | -20% (5893, 8%) | -17% (59, 39%) | -40% (181, 27%) |
| no_stop_tp100 | -61% (5129, 15%) | -20% (5893, 7%) | -15% (59, 31%) | -40% (181, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 152362. Outcomes:

- missed_window: 96138
- low_liquidity: 27655
- proven_liquidity_gone: 12960
- no_momentum: 5940
- research_failed: 5123
- simulated failed buy: 2037
- proven_low_volume: 1938
- proven_price_collapsed_or_parabolic: 210
- proven: 181
- proven_no_uptrend: 90
- dip: 60
- research_passed: 30

Warning: 1259 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
