# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T08:56:59Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 32. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4218 | 12% | -64.5% | -66 to -63 | -272551 |
| all momentum | 4245 | 12% | -64.2% | -66 to -62 | -273128 |
| control | 5066 | 6% | -19.4% | -20 to -18 | -98821 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4224, 12%) | -19% (5066, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4224, 13%) | -20% (5066, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4224, 14%) | -20% (5066, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4224, 15%) | -20% (5066, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4224, 14%) | -20% (5066, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 133286. Outcomes:

- missed_window: 85209
- low_liquidity: 23415
- proven_liquidity_gone: 11399
- no_momentum: 5128
- research_failed: 4232
- simulated failed buy: 1731
- proven_low_volume: 1697
- proven_price_collapsed_or_parabolic: 179
- proven: 145
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1066 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
