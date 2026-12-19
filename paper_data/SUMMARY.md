# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T07:07:36Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 24. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5846 | 14% | -60.5% | -62 to -59 | -353990 |
| all momentum | 5879 | 14% | -60.2% | -62 to -59 | -354597 |
| control | 6543 | 7% | -19.1% | -20 to -18 | -125731 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 205 | 24% | -41.5% | -48 to -34 | -8519 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5858, 14%) | -19% (6543, 7%) | -14% (66, 26%) | -41% (205, 24%) |
| wide_sl50_tp100 | -60% (5858, 15%) | -19% (6543, 7%) | -12% (66, 30%) | -42% (205, 24%) |
| sl30_tp50 | -63% (5858, 16%) | -19% (6543, 8%) | -17% (66, 33%) | -42% (205, 24%) |
| sl50_tp50 | -63% (5858, 17%) | -19% (6543, 8%) | -16% (66, 38%) | -42% (205, 25%) |
| no_stop_tp100 | -60% (5858, 15%) | -20% (6543, 7%) | -13% (66, 30%) | -42% (205, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 169211. Outcomes:

- missed_window: 105759
- low_liquidity: 31395
- proven_liquidity_gone: 14586
- no_momentum: 6596
- research_failed: 5860
- simulated failed buy: 2275
- proven_low_volume: 2112
- proven_price_collapsed_or_parabolic: 224
- proven: 206
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1380 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
