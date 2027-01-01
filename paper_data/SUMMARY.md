# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T08:40:38Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 18. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7508 | 14% | -57.3% | -59 to -56 | -430566 |
| all momentum | 7546 | 14% | -57.1% | -59 to -56 | -431334 |
| control | 8122 | 7% | -18.8% | -20 to -18 | -153185 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 300 | 27% | -41.7% | -48 to -35 | -12546 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7525, 14%) | -19% (8122, 7%) | -12% (77, 26%) | -42% (300, 27%) |
| wide_sl50_tp100 | -57% (7525, 15%) | -19% (8122, 7%) | -10% (77, 31%) | -42% (300, 28%) |
| sl30_tp50 | -60% (7525, 16%) | -19% (8122, 8%) | -16% (77, 32%) | -42% (300, 28%) |
| sl50_tp50 | -60% (7525, 17%) | -19% (8122, 8%) | -15% (77, 38%) | -42% (300, 29%) |
| no_stop_tp100 | -57% (7525, 15%) | -19% (8122, 8%) | -10% (77, 31%) | -42% (300, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 221953. Outcomes:

- missed_window: 137479
- low_liquidity: 42621
- proven_liquidity_gone: 19949
- no_momentum: 8177
- research_failed: 7515
- simulated failed buy: 2811
- proven_low_volume: 2566
- proven: 300
- proven_price_collapsed_or_parabolic: 293
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1685 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
