# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-03T12:24:58Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 11. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4437 | 12% | -63.6% | -65 to -62 | -282810 |
| all momentum | 4464 | 12% | -63.4% | -65 to -62 | -283388 |
| control | 5279 | 6% | -19.3% | -20 to -18 | -102155 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 148 | 30% | -32.9% | -41 to -24 | -4878 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4443, 13%) | -19% (5279, 6%) | -13% (48, 27%) | -33% (148, 30%) |
| wide_sl50_tp100 | -63% (4443, 14%) | -19% (5279, 7%) | -13% (48, 31%) | -34% (148, 30%) |
| sl30_tp50 | -66% (4443, 14%) | -19% (5279, 7%) | -17% (48, 33%) | -33% (148, 31%) |
| sl50_tp50 | -65% (4443, 16%) | -20% (5279, 8%) | -18% (48, 38%) | -34% (148, 31%) |
| no_stop_tp100 | -63% (4443, 14%) | -20% (5279, 7%) | -12% (48, 31%) | -35% (148, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 138658. Outcomes:

- missed_window: 88589
- low_liquidity: 24444
- proven_liquidity_gone: 11802
- no_momentum: 5327
- research_failed: 4442
- simulated failed buy: 1805
- proven_low_volume: 1759
- proven_price_collapsed_or_parabolic: 188
- proven: 149
- proven_no_uptrend: 77
- dip: 49
- research_passed: 27

Warning: 1118 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
