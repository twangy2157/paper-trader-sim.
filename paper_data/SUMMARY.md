# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T06:02:37Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7267 | 14% | -57.7% | -59 to -56 | -419685 |
| all momentum | 7305 | 14% | -57.5% | -59 to -56 | -420453 |
| control | 7865 | 7% | -18.6% | -19 to -18 | -147250 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 287 | 26% | -42.2% | -49 to -36 | -12139 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7284, 14%) | -19% (7865, 7%) | -11% (75, 27%) | -42% (287, 26%) |
| wide_sl50_tp100 | -57% (7284, 15%) | -19% (7865, 8%) | -8% (75, 32%) | -43% (287, 27%) |
| sl30_tp50 | -60% (7284, 16%) | -19% (7865, 8%) | -15% (75, 33%) | -43% (287, 26%) |
| sl50_tp50 | -60% (7284, 17%) | -19% (7865, 9%) | -14% (75, 39%) | -43% (287, 28%) |
| no_stop_tp100 | -57% (7284, 15%) | -19% (7865, 8%) | -9% (75, 32%) | -43% (287, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 210790. Outcomes:

- missed_window: 130226
- low_liquidity: 40382
- proven_liquidity_gone: 18985
- no_momentum: 7916
- research_failed: 7274
- simulated failed buy: 2726
- proven_low_volume: 2479
- proven: 289
- proven_price_collapsed_or_parabolic: 275
- proven_no_uptrend: 125
- dip: 75
- research_passed: 38

Warning: 1634 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
