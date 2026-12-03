# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-03T11:42:08Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 20. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4428 | 12% | -63.6% | -65 to -62 | -282064 |
| all momentum | 4455 | 13% | -63.4% | -65 to -62 | -282642 |
| control | 5271 | 6% | -19.3% | -20 to -18 | -102007 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 148 | 30% | -32.9% | -41 to -24 | -4878 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4434, 13%) | -19% (5271, 6%) | -13% (48, 27%) | -33% (148, 30%) |
| wide_sl50_tp100 | -63% (4434, 14%) | -19% (5271, 7%) | -13% (48, 31%) | -34% (148, 30%) |
| sl30_tp50 | -66% (4434, 14%) | -19% (5271, 7%) | -17% (48, 33%) | -33% (148, 31%) |
| sl50_tp50 | -65% (4434, 16%) | -20% (5271, 8%) | -18% (48, 38%) | -34% (148, 31%) |
| no_stop_tp100 | -63% (4434, 14%) | -20% (5271, 7%) | -12% (48, 31%) | -35% (148, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 138470. Outcomes:

- missed_window: 88463
- low_liquidity: 24420
- proven_liquidity_gone: 11777
- no_momentum: 5324
- research_failed: 4438
- simulated failed buy: 1803
- proven_low_volume: 1756
- proven_price_collapsed_or_parabolic: 188
- proven: 149
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1117 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
