# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T23:56:54Z. Bankroll cash (research-selected trades): 365.8111361514294. Open positions: 16. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 26 | 31% | -20.4% | -45 to 5 | -534 |
| momentum, not picked | 4191 | 12% | -64.6% | -66 to -63 | -271094 |
| all momentum | 4217 | 12% | -64.3% | -66 to -63 | -271628 |
| control | 5041 | 6% | -19.4% | -20 to -18 | -98268 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4196, 12%) | -19% (5041, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4196, 13%) | -20% (5041, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4196, 14%) | -20% (5041, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4196, 15%) | -20% (5041, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4196, 14%) | -20% (5041, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132572. Outcomes:

- missed_window: 84811
- low_liquidity: 23241
- proven_liquidity_gone: 11344
- no_momentum: 5090
- research_failed: 4201
- simulated failed buy: 1718
- proven_low_volume: 1694
- proven_price_collapsed_or_parabolic: 178
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1059 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
