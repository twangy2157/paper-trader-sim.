# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T06:13:43Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 11. Pools on watchlist: 67.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7271 | 14% | -57.7% | -59 to -56 | -419931 |
| all momentum | 7309 | 14% | -57.5% | -59 to -56 | -420699 |
| control | 7868 | 7% | -18.6% | -19 to -18 | -147280 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 287 | 26% | -42.2% | -49 to -36 | -12139 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7288, 14%) | -19% (7868, 7%) | -11% (75, 27%) | -42% (287, 26%) |
| wide_sl50_tp100 | -57% (7288, 15%) | -19% (7868, 8%) | -8% (75, 32%) | -43% (287, 27%) |
| sl30_tp50 | -60% (7288, 16%) | -19% (7868, 8%) | -15% (75, 33%) | -43% (287, 26%) |
| sl50_tp50 | -60% (7288, 17%) | -19% (7868, 9%) | -14% (75, 39%) | -43% (287, 28%) |
| no_stop_tp100 | -57% (7288, 15%) | -19% (7868, 8%) | -9% (75, 32%) | -43% (287, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 210834. Outcomes:

- missed_window: 130258
- low_liquidity: 40385
- proven_liquidity_gone: 18992
- no_momentum: 7917
- research_failed: 7275
- simulated failed buy: 2726
- proven_low_volume: 2479
- proven: 289
- proven_price_collapsed_or_parabolic: 275
- proven_no_uptrend: 125
- dip: 75
- research_passed: 38

Warning: 1634 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
