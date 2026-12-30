# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T07:08:12Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 20. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7274 | 14% | -57.7% | -59 to -56 | -420044 |
| all momentum | 7312 | 14% | -57.5% | -59 to -56 | -420812 |
| control | 7872 | 7% | -18.6% | -19 to -18 | -147490 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 287 | 26% | -42.2% | -49 to -36 | -12139 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7291, 14%) | -19% (7872, 7%) | -11% (75, 27%) | -42% (287, 26%) |
| wide_sl50_tp100 | -57% (7291, 15%) | -19% (7872, 8%) | -8% (75, 32%) | -43% (287, 27%) |
| sl30_tp50 | -60% (7291, 16%) | -19% (7872, 8%) | -15% (75, 33%) | -43% (287, 26%) |
| sl50_tp50 | -60% (7291, 17%) | -19% (7872, 9%) | -14% (75, 39%) | -43% (287, 28%) |
| no_stop_tp100 | -57% (7291, 15%) | -19% (7872, 8%) | -9% (75, 32%) | -43% (287, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 211079. Outcomes:

- missed_window: 130404
- low_liquidity: 40431
- proven_liquidity_gone: 19024
- no_momentum: 7922
- research_failed: 7286
- simulated failed buy: 2728
- proven_low_volume: 2481
- proven: 289
- proven_price_collapsed_or_parabolic: 276
- proven_no_uptrend: 125
- dip: 75
- research_passed: 38

Warning: 1634 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
