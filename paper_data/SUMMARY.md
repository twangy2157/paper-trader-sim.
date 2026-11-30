# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T00:49:33Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 21. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4198 | 12% | -64.5% | -66 to -63 | -271154 |
| all momentum | 4225 | 12% | -64.2% | -66 to -62 | -271732 |
| control | 5045 | 6% | -19.4% | -20 to -18 | -98476 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4204, 12%) | -19% (5045, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4204, 13%) | -20% (5045, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4204, 14%) | -20% (5045, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4204, 15%) | -20% (5045, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4204, 14%) | -20% (5045, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132745. Outcomes:

- missed_window: 84892
- low_liquidity: 23291
- proven_liquidity_gone: 11360
- no_momentum: 5099
- research_failed: 4209
- simulated failed buy: 1724
- proven_low_volume: 1697
- proven_price_collapsed_or_parabolic: 178
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1061 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
