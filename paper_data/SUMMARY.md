# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T01:57:41Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 25. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6089 | 14% | -60.3% | -62 to -59 | -367544 |
| all momentum | 6125 | 14% | -60.0% | -62 to -58 | -368236 |
| control | 6824 | 7% | -19.0% | -20 to -18 | -130577 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 215 | 25% | -40.8% | -48 to -34 | -8793 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6104, 14%) | -19% (6824, 7%) | -14% (67, 25%) | -41% (215, 25%) |
| wide_sl50_tp100 | -60% (6104, 15%) | -19% (6824, 7%) | -12% (67, 30%) | -41% (215, 26%) |
| sl30_tp50 | -63% (6104, 15%) | -19% (6824, 8%) | -17% (67, 33%) | -41% (215, 26%) |
| sl50_tp50 | -63% (6104, 17%) | -19% (6824, 8%) | -16% (67, 37%) | -42% (215, 26%) |
| no_stop_tp100 | -60% (6104, 15%) | -19% (6824, 7%) | -13% (67, 30%) | -41% (215, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 175764. Outcomes:

- missed_window: 109287
- low_liquidity: 32901
- proven_liquidity_gone: 15387
- no_momentum: 6880
- research_failed: 6100
- simulated failed buy: 2376
- proven_low_volume: 2175
- proven_price_collapsed_or_parabolic: 234
- proven: 217
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1434 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
