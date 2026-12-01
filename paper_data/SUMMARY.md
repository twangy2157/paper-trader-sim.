# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-01T05:26:37Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 23. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4295 | 12% | -64.3% | -66 to -63 | -276591 |
| all momentum | 4322 | 12% | -64.0% | -66 to -62 | -277168 |
| control | 5142 | 6% | -19.4% | -20 to -18 | -100184 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4301, 12%) | -19% (5142, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4301, 13%) | -20% (5142, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4301, 14%) | -20% (5142, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4301, 15%) | -20% (5142, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4301, 14%) | -20% (5142, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 135734. Outcomes:

- missed_window: 86845
- low_liquidity: 23883
- proven_liquidity_gone: 11555
- no_momentum: 5201
- research_failed: 4302
- simulated failed buy: 1752
- proven_low_volume: 1717
- proven_price_collapsed_or_parabolic: 181
- proven: 146
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1078 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
