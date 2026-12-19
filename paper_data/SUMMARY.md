# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T13:35:38Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 9. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5892 | 14% | -60.6% | -62 to -59 | -357393 |
| all momentum | 5925 | 14% | -60.3% | -62 to -59 | -357999 |
| control | 6590 | 7% | -19.1% | -20 to -18 | -126457 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -918 |
| proven pools | 208 | 25% | -40.6% | -48 to -34 | -8461 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5904, 14%) | -19% (6590, 7%) | -14% (66, 26%) | -41% (208, 25%) |
| wide_sl50_tp100 | -60% (5904, 15%) | -19% (6590, 7%) | -12% (66, 30%) | -41% (208, 25%) |
| sl30_tp50 | -63% (5904, 15%) | -19% (6590, 8%) | -17% (66, 33%) | -41% (208, 25%) |
| sl50_tp50 | -63% (5904, 17%) | -19% (6590, 8%) | -16% (66, 38%) | -41% (208, 25%) |
| no_stop_tp100 | -60% (5904, 15%) | -19% (6590, 7%) | -13% (66, 30%) | -41% (208, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 170290. Outcomes:

- missed_window: 106357
- low_liquidity: 31612
- proven_liquidity_gone: 14736
- no_momentum: 6638
- research_failed: 5897
- simulated failed buy: 2294
- proven_low_volume: 2126
- proven_price_collapsed_or_parabolic: 224
- proven: 208
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1392 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
