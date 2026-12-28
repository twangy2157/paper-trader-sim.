# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T08:53:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 13. Pools on watchlist: 66.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7067 | 14% | -57.8% | -59 to -56 | -409156 |
| all momentum | 7105 | 14% | -57.6% | -59 to -56 | -409924 |
| control | 7695 | 7% | -18.6% | -19 to -18 | -143718 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 275 | 26% | -41.7% | -48 to -35 | -11490 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7084, 14%) | -19% (7695, 7%) | -11% (74, 27%) | -42% (275, 26%) |
| wide_sl50_tp100 | -57% (7084, 15%) | -19% (7695, 8%) | -8% (74, 32%) | -42% (275, 27%) |
| sl30_tp50 | -60% (7084, 15%) | -19% (7695, 8%) | -15% (74, 34%) | -42% (275, 27%) |
| sl50_tp50 | -60% (7084, 17%) | -19% (7695, 8%) | -14% (74, 39%) | -42% (275, 28%) |
| no_stop_tp100 | -57% (7084, 15%) | -19% (7695, 8%) | -9% (74, 32%) | -42% (275, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 204086. Outcomes:

- missed_window: 126139
- low_liquidity: 38841
- proven_liquidity_gone: 18385
- no_momentum: 7747
- research_failed: 7071
- simulated failed buy: 2677
- proven_low_volume: 2446
- proven: 276
- proven_price_collapsed_or_parabolic: 270
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1603 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
