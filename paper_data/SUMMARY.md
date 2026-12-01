# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-01T04:11:41Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 12. Pools on watchlist: 64.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4283 | 12% | -64.4% | -66 to -63 | -276336 |
| all momentum | 4310 | 12% | -64.2% | -66 to -62 | -276913 |
| control | 5140 | 6% | -19.4% | -20 to -18 | -100169 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4289, 12%) | -19% (5140, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4289, 13%) | -20% (5140, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4289, 14%) | -20% (5140, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4289, 15%) | -20% (5140, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4289, 14%) | -20% (5140, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 135369. Outcomes:

- missed_window: 86622
- low_liquidity: 23810
- proven_liquidity_gone: 11524
- no_momentum: 5185
- research_failed: 4293
- simulated failed buy: 1748
- proven_low_volume: 1709
- proven_price_collapsed_or_parabolic: 181
- proven: 146
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1076 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
