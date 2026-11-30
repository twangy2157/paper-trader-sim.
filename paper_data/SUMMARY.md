# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T09:29:10Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 35. Pools on watchlist: 67.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4227 | 12% | -64.6% | -66 to -63 | -273359 |
| all momentum | 4254 | 12% | -64.3% | -66 to -62 | -273937 |
| control | 5071 | 6% | -19.4% | -20 to -18 | -98943 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4233, 12%) | -19% (5071, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4233, 13%) | -20% (5071, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4233, 14%) | -20% (5071, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4233, 15%) | -20% (5071, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4233, 14%) | -20% (5071, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 133387. Outcomes:

- missed_window: 85271
- low_liquidity: 23437
- proven_liquidity_gone: 11399
- no_momentum: 5136
- research_failed: 4241
- simulated failed buy: 1731
- proven_low_volume: 1697
- proven_price_collapsed_or_parabolic: 179
- proven: 145
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1066 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
