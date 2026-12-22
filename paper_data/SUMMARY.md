# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-22T15:57:09Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 17. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6241 | 14% | -60.1% | -62 to -59 | -375661 |
| all momentum | 6277 | 14% | -59.9% | -61 to -58 | -376352 |
| control | 7025 | 7% | -19.0% | -20 to -18 | -134003 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 224 | 25% | -40.9% | -48 to -34 | -9184 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6256, 14%) | -19% (7025, 7%) | -14% (67, 25%) | -41% (224, 25%) |
| wide_sl50_tp100 | -60% (6256, 15%) | -19% (7025, 7%) | -12% (67, 30%) | -41% (224, 25%) |
| sl30_tp50 | -63% (6256, 15%) | -19% (7025, 8%) | -17% (67, 33%) | -41% (224, 25%) |
| sl50_tp50 | -62% (6256, 17%) | -19% (7025, 8%) | -16% (67, 37%) | -42% (224, 26%) |
| no_stop_tp100 | -60% (6256, 15%) | -19% (7025, 8%) | -13% (67, 30%) | -42% (224, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 180088. Outcomes:

- missed_window: 111535
- low_liquidity: 34042
- proven_liquidity_gone: 15869
- no_momentum: 7077
- research_failed: 6250
- simulated failed buy: 2428
- proven_low_volume: 2216
- proven_price_collapsed_or_parabolic: 239
- proven: 224
- proven_no_uptrend: 105
- dip: 67
- research_passed: 36

Warning: 1463 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
