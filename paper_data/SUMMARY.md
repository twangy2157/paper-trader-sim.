# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T06:31:50Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 6. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7051 | 14% | -57.9% | -59 to -56 | -408595 |
| all momentum | 7089 | 14% | -57.7% | -59 to -56 | -409363 |
| control | 7677 | 7% | -18.6% | -19 to -18 | -143388 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 275 | 26% | -41.7% | -48 to -35 | -11490 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7068, 14%) | -19% (7677, 7%) | -11% (74, 27%) | -42% (275, 26%) |
| wide_sl50_tp100 | -58% (7068, 15%) | -19% (7677, 8%) | -8% (74, 32%) | -42% (275, 27%) |
| sl30_tp50 | -60% (7068, 15%) | -19% (7677, 8%) | -15% (74, 34%) | -42% (275, 27%) |
| sl50_tp50 | -60% (7068, 17%) | -19% (7677, 8%) | -14% (74, 39%) | -42% (275, 28%) |
| no_stop_tp100 | -57% (7068, 15%) | -19% (7677, 8%) | -9% (74, 32%) | -42% (275, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 203434. Outcomes:

- missed_window: 125735
- low_liquidity: 38713
- proven_liquidity_gone: 18321
- no_momentum: 7724
- research_failed: 7054
- simulated failed buy: 2668
- proven_low_volume: 2441
- proven: 275
- proven_price_collapsed_or_parabolic: 269
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1597 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
