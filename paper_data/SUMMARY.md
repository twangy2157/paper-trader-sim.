# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T04:01:09Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 15. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6448 | 14% | -59.8% | -61 to -58 | -386266 |
| all momentum | 6484 | 14% | -59.6% | -61 to -58 | -386958 |
| control | 7199 | 7% | -18.9% | -20 to -18 | -136417 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 231 | 25% | -40.4% | -48 to -33 | -9343 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6463, 14%) | -19% (7199, 7%) | -14% (67, 25%) | -40% (231, 25%) |
| wide_sl50_tp100 | -59% (6463, 15%) | -19% (7199, 7%) | -12% (67, 30%) | -41% (231, 26%) |
| sl30_tp50 | -62% (6463, 16%) | -19% (7199, 8%) | -17% (67, 33%) | -40% (231, 26%) |
| sl50_tp50 | -62% (6463, 17%) | -19% (7199, 8%) | -16% (67, 37%) | -41% (231, 27%) |
| no_stop_tp100 | -60% (6463, 15%) | -19% (7199, 8%) | -13% (67, 30%) | -41% (231, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 186502. Outcomes:

- missed_window: 115247
- low_liquidity: 35511
- proven_liquidity_gone: 16577
- no_momentum: 7250
- research_failed: 6455
- simulated failed buy: 2493
- proven_low_volume: 2278
- proven_price_collapsed_or_parabolic: 246
- proven: 232
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1507 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
