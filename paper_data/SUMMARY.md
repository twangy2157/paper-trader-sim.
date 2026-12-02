# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-02T05:27:58Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 18. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4348 | 12% | -64.1% | -66 to -62 | -278989 |
| all momentum | 4375 | 12% | -63.8% | -66 to -62 | -279567 |
| control | 5194 | 6% | -19.4% | -20 to -18 | -101068 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 147 | 31% | -32.4% | -41 to -24 | -4777 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4354, 12%) | -19% (5194, 6%) | -13% (48, 27%) | -32% (147, 31%) |
| wide_sl50_tp100 | -64% (4354, 13%) | -20% (5194, 7%) | -13% (48, 31%) | -33% (147, 31%) |
| sl30_tp50 | -66% (4354, 14%) | -20% (5194, 7%) | -17% (48, 33%) | -32% (147, 31%) |
| sl50_tp50 | -66% (4354, 15%) | -20% (5194, 8%) | -18% (48, 38%) | -33% (147, 31%) |
| no_stop_tp100 | -64% (4354, 14%) | -20% (5194, 7%) | -12% (48, 31%) | -34% (147, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 136960. Outcomes:

- missed_window: 87569
- low_liquidity: 24143
- proven_liquidity_gone: 11647
- no_momentum: 5247
- research_failed: 4357
- simulated failed buy: 1774
- proven_low_volume: 1739
- proven_price_collapsed_or_parabolic: 185
- proven: 147
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1089 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
