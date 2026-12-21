# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T06:27:40Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 29. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6104 | 14% | -60.2% | -62 to -59 | -368136 |
| all momentum | 6140 | 14% | -60.0% | -61 to -58 | -368827 |
| control | 6845 | 7% | -19.0% | -20 to -18 | -130923 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 219 | 25% | -41.5% | -48 to -34 | -9097 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6119, 14%) | -19% (6845, 7%) | -14% (67, 25%) | -41% (219, 25%) |
| wide_sl50_tp100 | -60% (6119, 15%) | -19% (6845, 7%) | -12% (67, 30%) | -42% (219, 25%) |
| sl30_tp50 | -63% (6119, 15%) | -19% (6845, 8%) | -17% (67, 33%) | -42% (219, 25%) |
| sl50_tp50 | -63% (6119, 17%) | -19% (6845, 8%) | -16% (67, 37%) | -42% (219, 26%) |
| no_stop_tp100 | -60% (6119, 15%) | -19% (6845, 8%) | -13% (67, 30%) | -42% (219, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 176302. Outcomes:

- missed_window: 109563
- low_liquidity: 33018
- proven_liquidity_gone: 15465
- no_momentum: 6903
- research_failed: 6117
- simulated failed buy: 2385
- proven_low_volume: 2189
- proven_price_collapsed_or_parabolic: 234
- proven: 221
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1439 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
