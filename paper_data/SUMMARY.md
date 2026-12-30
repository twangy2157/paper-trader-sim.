# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T07:52:42Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 18. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7283 | 14% | -57.6% | -59 to -56 | -419820 |
| all momentum | 7321 | 14% | -57.4% | -59 to -56 | -420588 |
| control | 7877 | 7% | -18.7% | -19 to -18 | -147616 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 289 | 26% | -42.2% | -48 to -36 | -12224 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7300, 14%) | -19% (7877, 7%) | -11% (75, 27%) | -42% (289, 26%) |
| wide_sl50_tp100 | -57% (7300, 15%) | -19% (7877, 8%) | -8% (75, 32%) | -43% (289, 27%) |
| sl30_tp50 | -60% (7300, 16%) | -19% (7877, 8%) | -15% (75, 33%) | -43% (289, 27%) |
| sl50_tp50 | -60% (7300, 17%) | -19% (7877, 9%) | -14% (75, 39%) | -43% (289, 28%) |
| no_stop_tp100 | -57% (7300, 15%) | -19% (7877, 8%) | -9% (75, 32%) | -43% (289, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 211245. Outcomes:

- missed_window: 130499
- low_liquidity: 40471
- proven_liquidity_gone: 19035
- no_momentum: 7930
- research_failed: 7292
- simulated failed buy: 2734
- proven_low_volume: 2481
- proven: 289
- proven_price_collapsed_or_parabolic: 276
- proven_no_uptrend: 125
- dip: 75
- research_passed: 38

Warning: 1638 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
