# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T00:28:44Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 22. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4195 | 12% | -64.5% | -66 to -63 | -270920 |
| all momentum | 4222 | 12% | -64.2% | -66 to -62 | -271497 |
| control | 5043 | 6% | -19.4% | -20 to -18 | -98374 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4201, 12%) | -19% (5043, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4201, 13%) | -20% (5043, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4201, 14%) | -20% (5043, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4201, 15%) | -20% (5043, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4201, 14%) | -20% (5043, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132674. Outcomes:

- missed_window: 84857
- low_liquidity: 23273
- proven_liquidity_gone: 11350
- no_momentum: 5096
- research_failed: 4208
- simulated failed buy: 1723
- proven_low_volume: 1694
- proven_price_collapsed_or_parabolic: 178
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1061 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
