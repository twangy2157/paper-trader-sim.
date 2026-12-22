# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-22T00:41:09Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 6. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6188 | 14% | -60.1% | -62 to -59 | -372290 |
| all momentum | 6224 | 14% | -59.8% | -61 to -58 | -372982 |
| control | 6954 | 7% | -19.0% | -20 to -18 | -132784 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 223 | 25% | -40.9% | -48 to -34 | -9149 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6203, 14%) | -19% (6954, 7%) | -14% (67, 25%) | -41% (223, 25%) |
| wide_sl50_tp100 | -60% (6203, 15%) | -19% (6954, 7%) | -12% (67, 30%) | -41% (223, 26%) |
| sl30_tp50 | -63% (6203, 15%) | -19% (6954, 8%) | -17% (67, 33%) | -41% (223, 26%) |
| sl50_tp50 | -62% (6203, 17%) | -19% (6954, 8%) | -16% (67, 37%) | -42% (223, 26%) |
| no_stop_tp100 | -60% (6203, 15%) | -19% (6954, 8%) | -13% (67, 30%) | -41% (223, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 178598. Outcomes:

- missed_window: 110779
- low_liquidity: 33612
- proven_liquidity_gone: 15738
- no_momentum: 7001
- research_failed: 6191
- simulated failed buy: 2408
- proven_low_volume: 2203
- proven_price_collapsed_or_parabolic: 236
- proven: 223
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1449 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
