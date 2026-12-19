# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T10:01:09Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 19. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5877 | 14% | -60.5% | -62 to -59 | -356243 |
| all momentum | 5910 | 14% | -60.3% | -62 to -59 | -356850 |
| control | 6567 | 7% | -19.1% | -20 to -18 | -126081 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 206 | 24% | -41.0% | -49 to -34 | -8453 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5889, 14%) | -19% (6567, 7%) | -14% (66, 26%) | -41% (206, 24%) |
| wide_sl50_tp100 | -60% (5889, 15%) | -19% (6567, 7%) | -12% (66, 30%) | -41% (206, 25%) |
| sl30_tp50 | -63% (5889, 16%) | -19% (6567, 8%) | -17% (66, 33%) | -41% (206, 25%) |
| sl50_tp50 | -63% (5889, 17%) | -19% (6567, 8%) | -16% (66, 38%) | -42% (206, 25%) |
| no_stop_tp100 | -60% (5889, 15%) | -19% (6567, 7%) | -13% (66, 30%) | -41% (206, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 169852. Outcomes:

- missed_window: 106120
- low_liquidity: 31523
- proven_liquidity_gone: 14668
- no_momentum: 6623
- research_failed: 5883
- simulated failed buy: 2286
- proven_low_volume: 2120
- proven_price_collapsed_or_parabolic: 224
- proven: 207
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1386 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
