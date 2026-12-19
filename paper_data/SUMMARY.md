# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T03:09:11Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 18. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5826 | 14% | -60.6% | -62 to -59 | -353568 |
| all momentum | 5859 | 14% | -60.4% | -62 to -59 | -354175 |
| control | 6520 | 7% | -19.2% | -20 to -18 | -125473 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 204 | 24% | -41.5% | -49 to -34 | -8477 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5838, 14%) | -19% (6520, 7%) | -14% (66, 26%) | -41% (204, 24%) |
| wide_sl50_tp100 | -60% (5838, 15%) | -19% (6520, 7%) | -12% (66, 30%) | -42% (204, 25%) |
| sl30_tp50 | -63% (5838, 15%) | -19% (6520, 8%) | -17% (66, 33%) | -42% (204, 25%) |
| sl50_tp50 | -63% (5838, 17%) | -19% (6520, 8%) | -16% (66, 38%) | -42% (204, 25%) |
| no_stop_tp100 | -60% (5838, 15%) | -20% (6520, 7%) | -13% (66, 30%) | -42% (204, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 168699. Outcomes:

- missed_window: 105506
- low_liquidity: 31277
- proven_liquidity_gone: 14511
- no_momentum: 6571
- research_failed: 5836
- simulated failed buy: 2267
- proven_low_volume: 2105
- proven_price_collapsed_or_parabolic: 224
- proven: 205
- proven_no_uptrend: 98
- dip: 66
- research_passed: 33

Warning: 1376 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
