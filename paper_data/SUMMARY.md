# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T04:32:10Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 11. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6313 | 14% | -60.0% | -62 to -58 | -379302 |
| all momentum | 6349 | 14% | -59.8% | -61 to -58 | -379993 |
| control | 7094 | 7% | -18.9% | -20 to -18 | -134968 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 225 | 25% | -40.8% | -48 to -33 | -9188 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6328, 14%) | -19% (7094, 7%) | -14% (67, 25%) | -41% (225, 25%) |
| wide_sl50_tp100 | -60% (6328, 15%) | -19% (7094, 7%) | -12% (67, 30%) | -41% (225, 25%) |
| sl30_tp50 | -63% (6328, 15%) | -19% (7094, 8%) | -17% (67, 33%) | -41% (225, 25%) |
| sl50_tp50 | -62% (6328, 17%) | -19% (7094, 8%) | -16% (67, 37%) | -42% (225, 26%) |
| no_stop_tp100 | -60% (6328, 15%) | -19% (7094, 8%) | -13% (67, 30%) | -41% (225, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 182457. Outcomes:

- missed_window: 112941
- low_liquidity: 34572
- proven_liquidity_gone: 16113
- no_momentum: 7143
- research_failed: 6316
- simulated failed buy: 2444
- proven_low_volume: 2246
- proven_price_collapsed_or_parabolic: 241
- proven: 228
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1477 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
