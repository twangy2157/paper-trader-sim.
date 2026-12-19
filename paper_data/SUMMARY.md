# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T05:08:09Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 7. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5836 | 14% | -60.5% | -62 to -59 | -353671 |
| all momentum | 5869 | 14% | -60.3% | -62 to -59 | -354278 |
| control | 6527 | 7% | -19.2% | -20 to -18 | -125706 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 205 | 24% | -41.5% | -48 to -34 | -8519 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5848, 14%) | -19% (6527, 7%) | -14% (66, 26%) | -41% (205, 24%) |
| wide_sl50_tp100 | -60% (5848, 15%) | -19% (6527, 7%) | -12% (66, 30%) | -42% (205, 24%) |
| sl30_tp50 | -63% (5848, 16%) | -19% (6527, 8%) | -17% (66, 33%) | -42% (205, 24%) |
| sl50_tp50 | -63% (5848, 17%) | -20% (6527, 8%) | -16% (66, 38%) | -42% (205, 25%) |
| no_stop_tp100 | -60% (5848, 15%) | -20% (6527, 7%) | -13% (66, 30%) | -42% (205, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 168850. Outcomes:

- missed_window: 105604
- low_liquidity: 31297
- proven_liquidity_gone: 14537
- no_momentum: 6576
- research_failed: 5838
- simulated failed buy: 2267
- proven_low_volume: 2105
- proven_price_collapsed_or_parabolic: 224
- proven: 205
- proven_no_uptrend: 98
- dip: 66
- research_passed: 33

Warning: 1376 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
