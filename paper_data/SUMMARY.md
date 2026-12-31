# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T03:06:33Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 14. Pools on watchlist: 61.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7363 | 14% | -57.5% | -59 to -56 | -424373 |
| all momentum | 7401 | 14% | -57.4% | -59 to -56 | -425141 |
| control | 7976 | 7% | -18.7% | -19 to -18 | -149518 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 293 | 27% | -42.2% | -48 to -36 | -12372 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7380, 14%) | -19% (7976, 7%) | -11% (75, 27%) | -42% (293, 27%) |
| wide_sl50_tp100 | -57% (7380, 15%) | -19% (7976, 8%) | -8% (75, 32%) | -43% (293, 27%) |
| sl30_tp50 | -60% (7380, 16%) | -19% (7976, 8%) | -15% (75, 33%) | -43% (293, 27%) |
| sl50_tp50 | -60% (7380, 17%) | -19% (7976, 8%) | -14% (75, 39%) | -43% (293, 28%) |
| no_stop_tp100 | -57% (7380, 15%) | -19% (7976, 8%) | -9% (75, 32%) | -42% (293, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 215799. Outcomes:

- missed_window: 133643
- low_liquidity: 41293
- proven_liquidity_gone: 19377
- no_momentum: 8023
- research_failed: 7371
- simulated failed buy: 2763
- proven_low_volume: 2513
- proven: 295
- proven_price_collapsed_or_parabolic: 281
- proven_no_uptrend: 126
- dip: 76
- research_passed: 38

Warning: 1655 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
