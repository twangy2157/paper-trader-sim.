# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T06:56:15Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 19. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6318 | 14% | -59.9% | -61 to -58 | -379318 |
| all momentum | 6354 | 14% | -59.7% | -61 to -58 | -380010 |
| control | 7103 | 7% | -18.9% | -20 to -18 | -135132 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 226 | 25% | -40.5% | -48 to -33 | -9163 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6333, 14%) | -19% (7103, 7%) | -14% (67, 25%) | -40% (226, 25%) |
| wide_sl50_tp100 | -60% (6333, 15%) | -19% (7103, 7%) | -12% (67, 30%) | -41% (226, 26%) |
| sl30_tp50 | -63% (6333, 15%) | -19% (7103, 8%) | -17% (67, 33%) | -41% (226, 26%) |
| sl50_tp50 | -62% (6333, 17%) | -19% (7103, 8%) | -16% (67, 37%) | -41% (226, 26%) |
| no_stop_tp100 | -60% (6333, 15%) | -19% (7103, 8%) | -13% (67, 30%) | -41% (226, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 182736. Outcomes:

- missed_window: 113079
- low_liquidity: 34635
- proven_liquidity_gone: 16158
- no_momentum: 7152
- research_failed: 6329
- simulated failed buy: 2450
- proven_low_volume: 2250
- proven_price_collapsed_or_parabolic: 241
- proven: 229
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1481 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
