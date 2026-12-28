# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T09:15:36Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 12. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7070 | 14% | -57.8% | -59 to -56 | -409141 |
| all momentum | 7108 | 14% | -57.6% | -59 to -56 | -409909 |
| control | 7698 | 7% | -18.6% | -19 to -18 | -143826 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 275 | 26% | -41.7% | -48 to -35 | -11490 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7087, 14%) | -19% (7698, 7%) | -11% (74, 27%) | -42% (275, 26%) |
| wide_sl50_tp100 | -57% (7087, 15%) | -19% (7698, 8%) | -8% (74, 32%) | -42% (275, 27%) |
| sl30_tp50 | -60% (7087, 15%) | -19% (7698, 8%) | -15% (74, 34%) | -42% (275, 27%) |
| sl50_tp50 | -60% (7087, 17%) | -19% (7698, 8%) | -14% (74, 39%) | -42% (275, 28%) |
| no_stop_tp100 | -57% (7087, 15%) | -19% (7698, 8%) | -9% (74, 32%) | -42% (275, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 204182. Outcomes:

- missed_window: 126196
- low_liquidity: 38862
- proven_liquidity_gone: 18397
- no_momentum: 7749
- research_failed: 7073
- simulated failed buy: 2677
- proven_low_volume: 2447
- proven: 277
- proven_price_collapsed_or_parabolic: 270
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1604 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
