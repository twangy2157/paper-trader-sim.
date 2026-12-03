# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-03T10:27:11Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 14. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4414 | 12% | -63.7% | -65 to -62 | -281632 |
| all momentum | 4441 | 12% | -63.5% | -65 to -62 | -282210 |
| control | 5263 | 6% | -19.3% | -20 to -18 | -101787 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 148 | 30% | -32.9% | -41 to -24 | -4878 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4420, 13%) | -19% (5263, 6%) | -13% (48, 27%) | -33% (148, 30%) |
| wide_sl50_tp100 | -63% (4420, 14%) | -19% (5263, 7%) | -13% (48, 31%) | -34% (148, 30%) |
| sl30_tp50 | -66% (4420, 14%) | -19% (5263, 7%) | -17% (48, 33%) | -33% (148, 31%) |
| sl50_tp50 | -65% (4420, 16%) | -20% (5263, 8%) | -18% (48, 38%) | -34% (148, 31%) |
| no_stop_tp100 | -63% (4420, 14%) | -20% (5263, 7%) | -12% (48, 31%) | -35% (148, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 138199. Outcomes:

- missed_window: 88311
- low_liquidity: 24363
- proven_liquidity_gone: 11756
- no_momentum: 5313
- research_failed: 4422
- simulated failed buy: 1799
- proven_low_volume: 1748
- proven_price_collapsed_or_parabolic: 187
- proven: 148
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1111 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
