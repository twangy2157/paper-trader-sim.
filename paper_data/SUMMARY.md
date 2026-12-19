# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T13:24:41Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 13. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5888 | 14% | -60.6% | -62 to -59 | -357187 |
| all momentum | 5921 | 14% | -60.3% | -62 to -59 | -357794 |
| control | 6589 | 7% | -19.1% | -20 to -18 | -126357 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 208 | 25% | -40.6% | -48 to -34 | -8461 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5900, 14%) | -19% (6589, 7%) | -14% (66, 26%) | -41% (208, 25%) |
| wide_sl50_tp100 | -60% (5900, 15%) | -19% (6589, 7%) | -12% (66, 30%) | -41% (208, 25%) |
| sl30_tp50 | -63% (5900, 15%) | -19% (6589, 8%) | -17% (66, 33%) | -41% (208, 25%) |
| sl50_tp50 | -63% (5900, 17%) | -19% (6589, 8%) | -16% (66, 38%) | -41% (208, 25%) |
| no_stop_tp100 | -60% (5900, 15%) | -19% (6589, 7%) | -13% (66, 30%) | -41% (208, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 170251. Outcomes:

- missed_window: 106334
- low_liquidity: 31601
- proven_liquidity_gone: 14733
- no_momentum: 6637
- research_failed: 5897
- simulated failed buy: 2293
- proven_low_volume: 2126
- proven_price_collapsed_or_parabolic: 224
- proven: 208
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1391 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
