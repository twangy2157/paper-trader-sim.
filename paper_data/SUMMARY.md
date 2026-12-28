# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T10:42:37Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 18. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7078 | 14% | -57.8% | -59 to -56 | -409561 |
| all momentum | 7116 | 14% | -57.6% | -59 to -56 | -410329 |
| control | 7711 | 7% | -18.6% | -19 to -18 | -144138 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 275 | 26% | -41.7% | -48 to -35 | -11490 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7095, 14%) | -19% (7711, 7%) | -11% (74, 27%) | -42% (275, 26%) |
| wide_sl50_tp100 | -57% (7095, 15%) | -19% (7711, 8%) | -8% (74, 32%) | -42% (275, 27%) |
| sl30_tp50 | -60% (7095, 15%) | -19% (7711, 8%) | -15% (74, 34%) | -42% (275, 27%) |
| sl50_tp50 | -60% (7095, 17%) | -19% (7711, 8%) | -14% (74, 39%) | -42% (275, 28%) |
| no_stop_tp100 | -57% (7095, 15%) | -19% (7711, 8%) | -9% (74, 32%) | -42% (275, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 204511. Outcomes:

- missed_window: 126372
- low_liquidity: 38947
- proven_liquidity_gone: 18433
- no_momentum: 7766
- research_failed: 7082
- simulated failed buy: 2682
- proven_low_volume: 2447
- proven: 278
- proven_price_collapsed_or_parabolic: 270
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1607 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
