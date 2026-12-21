# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T05:55:12Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 20. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6103 | 14% | -60.2% | -62 to -59 | -368036 |
| all momentum | 6139 | 14% | -60.0% | -62 to -58 | -368727 |
| control | 6843 | 7% | -19.0% | -20 to -18 | -130734 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 219 | 25% | -41.5% | -48 to -34 | -9097 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6118, 14%) | -19% (6843, 7%) | -14% (67, 25%) | -41% (219, 25%) |
| wide_sl50_tp100 | -60% (6118, 15%) | -19% (6843, 7%) | -12% (67, 30%) | -42% (219, 25%) |
| sl30_tp50 | -63% (6118, 15%) | -19% (6843, 8%) | -17% (67, 33%) | -42% (219, 25%) |
| sl50_tp50 | -63% (6118, 17%) | -19% (6843, 8%) | -16% (67, 37%) | -42% (219, 26%) |
| no_stop_tp100 | -60% (6118, 15%) | -19% (6843, 8%) | -13% (67, 30%) | -42% (219, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 176178. Outcomes:

- missed_window: 109502
- low_liquidity: 32988
- proven_liquidity_gone: 15447
- no_momentum: 6900
- research_failed: 6109
- simulated failed buy: 2384
- proven_low_volume: 2187
- proven_price_collapsed_or_parabolic: 234
- proven: 220
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1438 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
