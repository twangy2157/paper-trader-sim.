# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T23:33:28Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 19. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5944 | 14% | -60.4% | -62 to -59 | -359698 |
| all momentum | 5977 | 14% | -60.2% | -62 to -59 | -360305 |
| control | 6639 | 7% | -19.1% | -20 to -18 | -127501 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 209 | 25% | -40.3% | -48 to -33 | -8431 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5956, 14%) | -19% (6639, 7%) | -14% (67, 25%) | -40% (209, 25%) |
| wide_sl50_tp100 | -60% (5956, 15%) | -19% (6639, 7%) | -12% (67, 30%) | -40% (209, 25%) |
| sl30_tp50 | -63% (5956, 15%) | -19% (6639, 8%) | -17% (67, 33%) | -41% (209, 25%) |
| sl50_tp50 | -63% (5956, 17%) | -19% (6639, 8%) | -16% (67, 37%) | -41% (209, 26%) |
| no_stop_tp100 | -60% (5956, 15%) | -20% (6639, 7%) | -13% (67, 30%) | -41% (209, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 171571. Outcomes:

- missed_window: 107017
- low_liquidity: 31927
- proven_liquidity_gone: 14896
- no_momentum: 6695
- research_failed: 5951
- simulated failed buy: 2315
- proven_low_volume: 2136
- proven_price_collapsed_or_parabolic: 225
- proven: 209
- proven_no_uptrend: 100
- dip: 67
- research_passed: 33

Warning: 1402 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
