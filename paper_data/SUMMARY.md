# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T19:58:56Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 18. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6178 | 14% | -60.1% | -62 to -58 | -371641 |
| all momentum | 6214 | 14% | -59.8% | -61 to -58 | -372332 |
| control | 6940 | 7% | -19.0% | -20 to -18 | -132764 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 222 | 25% | -41.3% | -48 to -34 | -9178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6193, 14%) | -19% (6940, 7%) | -14% (67, 25%) | -41% (222, 25%) |
| wide_sl50_tp100 | -60% (6193, 15%) | -19% (6940, 7%) | -12% (67, 30%) | -41% (222, 25%) |
| sl30_tp50 | -63% (6193, 15%) | -19% (6940, 8%) | -17% (67, 33%) | -42% (222, 25%) |
| sl50_tp50 | -62% (6193, 17%) | -19% (6940, 8%) | -16% (67, 37%) | -42% (222, 26%) |
| no_stop_tp100 | -60% (6193, 15%) | -19% (6940, 8%) | -13% (67, 30%) | -42% (222, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 178386. Outcomes:

- missed_window: 110637
- low_liquidity: 33590
- proven_liquidity_gone: 15707
- no_momentum: 6995
- research_failed: 6184
- simulated failed buy: 2406
- proven_low_volume: 2201
- proven_price_collapsed_or_parabolic: 236
- proven: 223
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1448 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
