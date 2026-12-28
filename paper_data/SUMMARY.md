# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T07:26:29Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 20. Pools on watchlist: 109.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7052 | 14% | -57.9% | -59 to -56 | -408695 |
| all momentum | 7090 | 14% | -57.7% | -59 to -56 | -409463 |
| control | 7679 | 7% | -18.6% | -19 to -18 | -143395 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 275 | 26% | -41.7% | -48 to -35 | -11490 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7069, 14%) | -19% (7679, 7%) | -11% (74, 27%) | -42% (275, 26%) |
| wide_sl50_tp100 | -58% (7069, 15%) | -19% (7679, 8%) | -8% (74, 32%) | -42% (275, 27%) |
| sl30_tp50 | -60% (7069, 15%) | -19% (7679, 8%) | -15% (74, 34%) | -42% (275, 27%) |
| sl50_tp50 | -60% (7069, 17%) | -19% (7679, 8%) | -14% (74, 39%) | -42% (275, 28%) |
| no_stop_tp100 | -57% (7069, 15%) | -19% (7679, 8%) | -9% (74, 32%) | -42% (275, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 203685. Outcomes:

- missed_window: 125872
- low_liquidity: 38772
- proven_liquidity_gone: 18350
- no_momentum: 7733
- research_failed: 7062
- simulated failed buy: 2674
- proven_low_volume: 2443
- proven: 275
- proven_price_collapsed_or_parabolic: 270
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1602 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
