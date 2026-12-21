# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T16:57:59Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 27. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6150 | 14% | -60.1% | -62 to -59 | -370123 |
| all momentum | 6186 | 14% | -59.9% | -61 to -58 | -370814 |
| control | 6915 | 7% | -19.0% | -20 to -18 | -132135 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 221 | 25% | -41.0% | -48 to -34 | -9078 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6165, 14%) | -19% (6915, 7%) | -14% (67, 25%) | -41% (221, 25%) |
| wide_sl50_tp100 | -60% (6165, 15%) | -19% (6915, 7%) | -12% (67, 30%) | -41% (221, 25%) |
| sl30_tp50 | -63% (6165, 16%) | -19% (6915, 8%) | -17% (67, 33%) | -41% (221, 25%) |
| sl50_tp50 | -62% (6165, 17%) | -19% (6915, 8%) | -16% (67, 37%) | -42% (221, 26%) |
| no_stop_tp100 | -60% (6165, 15%) | -19% (6915, 8%) | -13% (67, 30%) | -41% (221, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 177682. Outcomes:

- missed_window: 110288
- low_liquidity: 33381
- proven_liquidity_gone: 15616
- no_momentum: 6969
- research_failed: 6166
- simulated failed buy: 2401
- proven_low_volume: 2196
- proven_price_collapsed_or_parabolic: 236
- proven: 222
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1445 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
