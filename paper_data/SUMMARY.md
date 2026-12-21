# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T02:19:00Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 15. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6094 | 14% | -60.2% | -62 to -59 | -367608 |
| all momentum | 6130 | 14% | -60.0% | -62 to -58 | -368299 |
| control | 6830 | 7% | -19.0% | -20 to -18 | -130564 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 215 | 25% | -40.8% | -48 to -34 | -8793 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6109, 14%) | -19% (6830, 7%) | -14% (67, 25%) | -41% (215, 25%) |
| wide_sl50_tp100 | -60% (6109, 15%) | -19% (6830, 7%) | -12% (67, 30%) | -41% (215, 26%) |
| sl30_tp50 | -63% (6109, 15%) | -19% (6830, 8%) | -17% (67, 33%) | -41% (215, 26%) |
| sl50_tp50 | -63% (6109, 17%) | -19% (6830, 8%) | -16% (67, 37%) | -42% (215, 26%) |
| no_stop_tp100 | -60% (6109, 15%) | -19% (6830, 7%) | -13% (67, 30%) | -41% (215, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 175828. Outcomes:

- missed_window: 109323
- low_liquidity: 32912
- proven_liquidity_gone: 15397
- no_momentum: 6880
- research_failed: 6101
- simulated failed buy: 2380
- proven_low_volume: 2177
- proven_price_collapsed_or_parabolic: 234
- proven: 217
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1436 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
