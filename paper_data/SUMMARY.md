# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T11:26:00Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 17. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4244 | 12% | -64.5% | -66 to -63 | -274280 |
| all momentum | 4271 | 12% | -64.3% | -66 to -62 | -274858 |
| control | 5096 | 6% | -19.4% | -20 to -18 | -99291 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4250, 12%) | -19% (5096, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4250, 13%) | -20% (5096, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4250, 14%) | -20% (5096, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4250, 15%) | -20% (5096, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4250, 14%) | -20% (5096, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 133991. Outcomes:

- missed_window: 85681
- low_liquidity: 23544
- proven_liquidity_gone: 11454
- no_momentum: 5147
- research_failed: 4254
- simulated failed buy: 1734
- proven_low_volume: 1702
- proven_price_collapsed_or_parabolic: 179
- proven: 145
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1069 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
