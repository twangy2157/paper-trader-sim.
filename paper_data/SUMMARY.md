# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T14:19:39Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 20. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5896 | 14% | -60.6% | -62 to -59 | -357602 |
| all momentum | 5929 | 14% | -60.3% | -62 to -59 | -358208 |
| control | 6593 | 7% | -19.1% | -20 to -18 | -126579 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -918 |
| proven pools | 208 | 25% | -40.6% | -48 to -34 | -8461 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5908, 14%) | -19% (6593, 7%) | -14% (66, 26%) | -41% (208, 25%) |
| wide_sl50_tp100 | -60% (5908, 15%) | -19% (6593, 7%) | -12% (66, 30%) | -41% (208, 25%) |
| sl30_tp50 | -63% (5908, 15%) | -19% (6593, 8%) | -17% (66, 33%) | -41% (208, 25%) |
| sl50_tp50 | -63% (5908, 17%) | -19% (6593, 8%) | -16% (66, 38%) | -41% (208, 25%) |
| no_stop_tp100 | -60% (5908, 15%) | -19% (6593, 7%) | -13% (66, 30%) | -41% (208, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 170417. Outcomes:

- missed_window: 106403
- low_liquidity: 31654
- proven_liquidity_gone: 14756
- no_momentum: 6646
- research_failed: 5906
- simulated failed buy: 2295
- proven_low_volume: 2126
- proven_price_collapsed_or_parabolic: 224
- proven: 208
- proven_no_uptrend: 99
- dip: 67
- research_passed: 33

Warning: 1393 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
