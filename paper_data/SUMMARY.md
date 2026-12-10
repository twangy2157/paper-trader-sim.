# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T01:25:09Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 19. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5056 | 13% | -61.9% | -64 to -60 | -313285 |
| all momentum | 5086 | 13% | -61.6% | -63 to -60 | -313974 |
| control | 5827 | 7% | -19.5% | -20 to -19 | -113961 |
| dip buy | 56 | 27% | -15.3% | -31 to 1 | -859 |
| proven pools | 177 | 26% | -39.0% | -47 to -31 | -6921 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5065, 13%) | -19% (5827, 7%) | -15% (56, 27%) | -39% (177, 26%) |
| wide_sl50_tp100 | -62% (5065, 14%) | -20% (5827, 7%) | -15% (56, 30%) | -39% (177, 27%) |
| sl30_tp50 | -64% (5065, 15%) | -20% (5827, 7%) | -17% (56, 36%) | -39% (177, 27%) |
| sl50_tp50 | -64% (5065, 16%) | -20% (5827, 8%) | -18% (56, 39%) | -39% (177, 27%) |
| no_stop_tp100 | -61% (5065, 15%) | -20% (5827, 7%) | -16% (56, 30%) | -40% (177, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 150974. Outcomes:

- missed_window: 95347
- low_liquidity: 27319
- proven_liquidity_gone: 12862
- no_momentum: 5881
- research_failed: 5064
- simulated failed buy: 2019
- proven_low_volume: 1923
- proven_price_collapsed_or_parabolic: 207
- proven: 178
- proven_no_uptrend: 88
- dip: 56
- research_passed: 30

Warning: 1250 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
