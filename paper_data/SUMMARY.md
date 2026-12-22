# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-22T16:18:42Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 12. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6245 | 14% | -60.1% | -62 to -59 | -375967 |
| all momentum | 6281 | 14% | -59.9% | -61 to -58 | -376658 |
| control | 7029 | 7% | -19.0% | -20 to -18 | -134101 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 224 | 25% | -40.9% | -48 to -34 | -9184 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6260, 14%) | -19% (7029, 7%) | -14% (67, 25%) | -41% (224, 25%) |
| wide_sl50_tp100 | -60% (6260, 15%) | -19% (7029, 7%) | -12% (67, 30%) | -41% (224, 25%) |
| sl30_tp50 | -63% (6260, 15%) | -19% (7029, 8%) | -17% (67, 33%) | -41% (224, 25%) |
| sl50_tp50 | -62% (6260, 17%) | -19% (7029, 8%) | -16% (67, 37%) | -42% (224, 26%) |
| no_stop_tp100 | -60% (6260, 15%) | -19% (7029, 8%) | -13% (67, 30%) | -42% (224, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 180170. Outcomes:

- missed_window: 111586
- low_liquidity: 34056
- proven_liquidity_gone: 15878
- no_momentum: 7078
- research_failed: 6252
- simulated failed buy: 2429
- proven_low_volume: 2219
- proven_price_collapsed_or_parabolic: 239
- proven: 224
- proven_no_uptrend: 106
- dip: 67
- research_passed: 36

Warning: 1463 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
