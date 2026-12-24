# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T15:23:29Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 19. Pools on watchlist: 112.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6500 | 14% | -59.7% | -61 to -58 | -388731 |
| all momentum | 6536 | 14% | -59.5% | -61 to -58 | -389423 |
| control | 7265 | 7% | -18.8% | -20 to -18 | -137079 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 234 | 25% | -41.1% | -48 to -35 | -9644 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6515, 14%) | -19% (7265, 7%) | -14% (67, 25%) | -41% (234, 25%) |
| wide_sl50_tp100 | -59% (6515, 15%) | -19% (7265, 8%) | -12% (67, 30%) | -42% (234, 25%) |
| sl30_tp50 | -62% (6515, 16%) | -19% (7265, 8%) | -17% (67, 33%) | -41% (234, 26%) |
| sl50_tp50 | -62% (6515, 17%) | -19% (7265, 8%) | -16% (67, 37%) | -42% (234, 26%) |
| no_stop_tp100 | -59% (6515, 15%) | -19% (7265, 8%) | -13% (67, 30%) | -42% (234, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 188714. Outcomes:

- missed_window: 116614
- low_liquidity: 35962
- proven_liquidity_gone: 16808
- no_momentum: 7319
- research_failed: 6508
- simulated failed buy: 2511
- proven_low_volume: 2294
- proven_price_collapsed_or_parabolic: 248
- proven: 234
- proven_no_uptrend: 112
- dip: 68
- research_passed: 36

Warning: 1520 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
