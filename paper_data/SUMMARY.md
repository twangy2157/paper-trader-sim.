# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T10:11:56Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 17. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5880 | 14% | -60.5% | -62 to -59 | -356478 |
| all momentum | 5913 | 14% | -60.3% | -62 to -59 | -357085 |
| control | 6568 | 7% | -19.1% | -20 to -18 | -126089 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 206 | 24% | -41.0% | -49 to -34 | -8453 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5892, 14%) | -19% (6568, 7%) | -14% (66, 26%) | -41% (206, 24%) |
| wide_sl50_tp100 | -60% (5892, 15%) | -19% (6568, 7%) | -12% (66, 30%) | -41% (206, 25%) |
| sl30_tp50 | -63% (5892, 15%) | -19% (6568, 8%) | -17% (66, 33%) | -41% (206, 25%) |
| sl50_tp50 | -63% (5892, 17%) | -19% (6568, 8%) | -16% (66, 38%) | -42% (206, 25%) |
| no_stop_tp100 | -60% (5892, 15%) | -19% (6568, 7%) | -13% (66, 30%) | -41% (206, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 169886. Outcomes:

- missed_window: 106137
- low_liquidity: 31531
- proven_liquidity_gone: 14675
- no_momentum: 6624
- research_failed: 5884
- simulated failed buy: 2286
- proven_low_volume: 2120
- proven_price_collapsed_or_parabolic: 224
- proven: 207
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1386 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
