# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-22T02:05:29Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 21. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6193 | 14% | -60.1% | -62 to -59 | -372723 |
| all momentum | 6229 | 14% | -59.9% | -61 to -58 | -373414 |
| control | 6960 | 7% | -19.0% | -20 to -18 | -132826 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 223 | 25% | -40.9% | -48 to -34 | -9149 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6208, 14%) | -19% (6960, 7%) | -14% (67, 25%) | -41% (223, 25%) |
| wide_sl50_tp100 | -60% (6208, 15%) | -19% (6960, 7%) | -12% (67, 30%) | -41% (223, 26%) |
| sl30_tp50 | -63% (6208, 15%) | -19% (6960, 8%) | -17% (67, 33%) | -41% (223, 26%) |
| sl50_tp50 | -62% (6208, 17%) | -19% (6960, 8%) | -16% (67, 37%) | -42% (223, 26%) |
| no_stop_tp100 | -60% (6208, 15%) | -19% (6960, 8%) | -13% (67, 30%) | -41% (223, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 178856. Outcomes:

- missed_window: 110866
- low_liquidity: 33726
- proven_liquidity_gone: 15764
- no_momentum: 7017
- research_failed: 6201
- simulated failed buy: 2411
- proven_low_volume: 2203
- proven_price_collapsed_or_parabolic: 237
- proven: 223
- proven_no_uptrend: 105
- dip: 67
- research_passed: 36

Warning: 1452 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
