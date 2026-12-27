# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T23:06:42Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7015 | 14% | -58.0% | -60 to -57 | -407184 |
| all momentum | 7053 | 14% | -57.8% | -59 to -56 | -407952 |
| control | 7632 | 7% | -18.6% | -19 to -18 | -142609 |
| dip buy | 71 | 28% | -10.2% | -25 to 4 | -727 |
| proven pools | 271 | 25% | -42.3% | -49 to -35 | -11484 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7032, 14%) | -19% (7632, 7%) | -10% (71, 28%) | -42% (271, 25%) |
| wide_sl50_tp100 | -58% (7032, 15%) | -19% (7632, 8%) | -8% (71, 32%) | -43% (271, 25%) |
| sl30_tp50 | -61% (7032, 15%) | -19% (7632, 8%) | -15% (71, 35%) | -43% (271, 26%) |
| sl50_tp50 | -60% (7032, 17%) | -19% (7632, 9%) | -14% (71, 39%) | -43% (271, 27%) |
| no_stop_tp100 | -58% (7032, 15%) | -19% (7632, 8%) | -9% (71, 32%) | -43% (271, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 202236. Outcomes:

- missed_window: 125067
- low_liquidity: 38434
- proven_liquidity_gone: 18169
- no_momentum: 7685
- research_failed: 7022
- simulated failed buy: 2653
- proven_low_volume: 2435
- proven: 271
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 72
- research_passed: 38

Warning: 1587 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
