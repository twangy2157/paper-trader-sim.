# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T09:02:29Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 32. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4138 | 12% | -64.6% | -66 to -63 | -267815 |
| all momentum | 4163 | 12% | -64.4% | -66 to -63 | -268311 |
| control | 4938 | 6% | -19.4% | -21 to -18 | -96304 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4142, 12%) | -19% (4938, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4142, 13%) | -20% (4938, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4142, 14%) | -20% (4938, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4142, 15%) | -20% (4938, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4142, 14%) | -20% (4938, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 131135. Outcomes:

- missed_window: 84023
- low_liquidity: 22934
- proven_liquidity_gone: 11205
- no_momentum: 5002
- research_failed: 4150
- simulated failed buy: 1690
- proven_low_volume: 1663
- proven_price_collapsed_or_parabolic: 175
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1043 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
