# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T10:15:42Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 21. Pools on watchlist: 57.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7300 | 14% | -57.6% | -59 to -56 | -420794 |
| all momentum | 7338 | 14% | -57.4% | -59 to -56 | -421562 |
| control | 7893 | 7% | -18.7% | -19 to -18 | -148096 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 289 | 26% | -42.2% | -48 to -36 | -12224 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7317, 14%) | -19% (7893, 7%) | -11% (75, 27%) | -42% (289, 26%) |
| wide_sl50_tp100 | -57% (7317, 15%) | -19% (7893, 8%) | -8% (75, 32%) | -43% (289, 27%) |
| sl30_tp50 | -60% (7317, 16%) | -19% (7893, 8%) | -15% (75, 33%) | -43% (289, 27%) |
| sl50_tp50 | -60% (7317, 17%) | -19% (7893, 9%) | -14% (75, 39%) | -43% (289, 28%) |
| no_stop_tp100 | -57% (7317, 15%) | -19% (7893, 8%) | -9% (75, 32%) | -43% (289, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 211865. Outcomes:

- missed_window: 130866
- low_liquidity: 40607
- proven_liquidity_gone: 19097
- no_momentum: 7947
- research_failed: 7311
- simulated failed buy: 2744
- proven_low_volume: 2489
- proven: 289
- proven_price_collapsed_or_parabolic: 276
- proven_no_uptrend: 126
- dip: 75
- research_passed: 38

Warning: 1643 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
