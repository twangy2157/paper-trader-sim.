# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T21:53:01Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 22. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4499 | 13% | -63.3% | -65 to -62 | -285111 |
| all momentum | 4526 | 13% | -63.0% | -65 to -61 | -285688 |
| control | 5341 | 6% | -19.4% | -20 to -18 | -104035 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 151 | 30% | -34.2% | -42 to -26 | -5178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4505, 13%) | -19% (5341, 6%) | -13% (49, 29%) | -34% (151, 30%) |
| wide_sl50_tp100 | -63% (4505, 14%) | -20% (5341, 7%) | -12% (49, 33%) | -35% (151, 30%) |
| sl30_tp50 | -65% (4505, 15%) | -20% (5341, 7%) | -16% (49, 35%) | -34% (151, 30%) |
| sl50_tp50 | -65% (4505, 16%) | -20% (5341, 8%) | -17% (49, 39%) | -35% (151, 30%) |
| no_stop_tp100 | -63% (4505, 14%) | -20% (5341, 7%) | -11% (49, 33%) | -36% (151, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 140155. Outcomes:

- missed_window: 89424
- low_liquidity: 24820
- proven_liquidity_gone: 11900
- no_momentum: 5394
- research_failed: 4511
- simulated failed buy: 1833
- proven_low_volume: 1780
- proven_price_collapsed_or_parabolic: 188
- proven: 151
- proven_no_uptrend: 77
- dip: 50
- research_passed: 27

Warning: 1136 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
