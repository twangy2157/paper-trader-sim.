# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T19:45:26Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 9. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5117 | 13% | -61.7% | -63 to -60 | -316093 |
| all momentum | 5147 | 13% | -61.5% | -63 to -60 | -316781 |
| control | 5891 | 7% | -19.5% | -20 to -19 | -115184 |
| dip buy | 59 | 27% | -14.0% | -29 to 0 | -829 |
| proven pools | 180 | 26% | -39.8% | -48 to -32 | -7174 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5126, 13%) | -19% (5891, 7%) | -14% (59, 27%) | -40% (180, 26%) |
| wide_sl50_tp100 | -61% (5126, 15%) | -20% (5891, 7%) | -14% (59, 31%) | -40% (180, 26%) |
| sl30_tp50 | -64% (5126, 15%) | -20% (5891, 8%) | -16% (59, 36%) | -40% (180, 26%) |
| sl50_tp50 | -64% (5126, 17%) | -20% (5891, 8%) | -17% (59, 39%) | -40% (180, 27%) |
| no_stop_tp100 | -61% (5126, 15%) | -20% (5891, 7%) | -15% (59, 31%) | -40% (180, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 152318. Outcomes:

- missed_window: 96099
- low_liquidity: 27654
- proven_liquidity_gone: 12960
- no_momentum: 5939
- research_failed: 5120
- simulated failed buy: 2037
- proven_low_volume: 1938
- proven_price_collapsed_or_parabolic: 210
- proven: 181
- proven_no_uptrend: 90
- dip: 60
- research_passed: 30

Warning: 1259 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
