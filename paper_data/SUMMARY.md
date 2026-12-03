# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-03T09:44:10Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 24. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4405 | 12% | -63.8% | -65 to -62 | -281259 |
| all momentum | 4432 | 12% | -63.5% | -65 to -62 | -281836 |
| control | 5252 | 6% | -19.3% | -20 to -18 | -101839 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 148 | 30% | -32.9% | -41 to -24 | -4878 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4411, 13%) | -19% (5252, 6%) | -13% (48, 27%) | -33% (148, 30%) |
| wide_sl50_tp100 | -63% (4411, 14%) | -20% (5252, 7%) | -13% (48, 31%) | -34% (148, 30%) |
| sl30_tp50 | -66% (4411, 14%) | -19% (5252, 7%) | -17% (48, 33%) | -33% (148, 31%) |
| sl50_tp50 | -65% (4411, 16%) | -20% (5252, 8%) | -18% (48, 38%) | -34% (148, 31%) |
| no_stop_tp100 | -63% (4411, 14%) | -20% (5252, 7%) | -12% (48, 31%) | -35% (148, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 138012. Outcomes:

- missed_window: 88184
- low_liquidity: 24339
- proven_liquidity_gone: 11732
- no_momentum: 5307
- research_failed: 4418
- simulated failed buy: 1798
- proven_low_volume: 1747
- proven_price_collapsed_or_parabolic: 187
- proven: 148
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1109 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
