# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T07:29:31Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 25. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5850 | 14% | -60.4% | -62 to -59 | -354106 |
| all momentum | 5883 | 14% | -60.2% | -62 to -59 | -354713 |
| control | 6545 | 7% | -19.1% | -20 to -18 | -125743 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 205 | 24% | -41.5% | -48 to -34 | -8519 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5862, 14%) | -19% (6545, 7%) | -14% (66, 26%) | -41% (205, 24%) |
| wide_sl50_tp100 | -60% (5862, 15%) | -19% (6545, 7%) | -12% (66, 30%) | -42% (205, 24%) |
| sl30_tp50 | -63% (5862, 16%) | -19% (6545, 8%) | -17% (66, 33%) | -42% (205, 24%) |
| sl50_tp50 | -63% (5862, 17%) | -19% (6545, 8%) | -16% (66, 38%) | -42% (205, 25%) |
| no_stop_tp100 | -60% (5862, 15%) | -20% (6545, 7%) | -13% (66, 30%) | -42% (205, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 169287. Outcomes:

- missed_window: 105794
- low_liquidity: 31415
- proven_liquidity_gone: 14597
- no_momentum: 6600
- research_failed: 5862
- simulated failed buy: 2277
- proven_low_volume: 2113
- proven_price_collapsed_or_parabolic: 224
- proven: 207
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1382 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
