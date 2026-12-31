# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T02:33:39Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 55.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7360 | 14% | -57.5% | -59 to -56 | -424165 |
| all momentum | 7398 | 14% | -57.4% | -59 to -56 | -424933 |
| control | 7971 | 7% | -18.7% | -19 to -18 | -149481 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 292 | 26% | -42.3% | -49 to -36 | -12381 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7377, 14%) | -19% (7971, 7%) | -11% (75, 27%) | -42% (292, 26%) |
| wide_sl50_tp100 | -57% (7377, 15%) | -19% (7971, 8%) | -8% (75, 32%) | -43% (292, 27%) |
| sl30_tp50 | -60% (7377, 16%) | -19% (7971, 8%) | -15% (75, 33%) | -43% (292, 27%) |
| sl50_tp50 | -60% (7377, 17%) | -19% (7971, 8%) | -14% (75, 39%) | -43% (292, 28%) |
| no_stop_tp100 | -57% (7377, 15%) | -19% (7971, 8%) | -9% (75, 32%) | -42% (292, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 215647. Outcomes:

- missed_window: 133548
- low_liquidity: 41257
- proven_liquidity_gone: 19363
- no_momentum: 8023
- research_failed: 7367
- simulated failed buy: 2763
- proven_low_volume: 2512
- proven: 293
- proven_price_collapsed_or_parabolic: 281
- proven_no_uptrend: 126
- dip: 76
- research_passed: 38

Warning: 1655 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
