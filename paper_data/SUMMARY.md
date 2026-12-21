# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T02:40:12Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 17. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6096 | 14% | -60.2% | -62 to -59 | -367624 |
| all momentum | 6132 | 14% | -60.0% | -61 to -58 | -368315 |
| control | 6832 | 7% | -19.0% | -20 to -18 | -130486 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 217 | 25% | -41.4% | -49 to -34 | -8993 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6111, 14%) | -19% (6832, 7%) | -14% (67, 25%) | -41% (217, 25%) |
| wide_sl50_tp100 | -60% (6111, 15%) | -19% (6832, 7%) | -12% (67, 30%) | -42% (217, 25%) |
| sl30_tp50 | -63% (6111, 15%) | -19% (6832, 8%) | -17% (67, 33%) | -42% (217, 25%) |
| sl50_tp50 | -63% (6111, 17%) | -19% (6832, 8%) | -16% (67, 37%) | -42% (217, 26%) |
| no_stop_tp100 | -60% (6111, 15%) | -19% (6832, 7%) | -13% (67, 30%) | -42% (217, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 175895. Outcomes:

- missed_window: 109354
- low_liquidity: 32928
- proven_liquidity_gone: 15409
- no_momentum: 6885
- research_failed: 6102
- simulated failed buy: 2380
- proven_low_volume: 2177
- proven_price_collapsed_or_parabolic: 234
- proven: 219
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1436 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
