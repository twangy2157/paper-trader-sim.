# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T08:07:47Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 24. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7501 | 14% | -57.3% | -59 to -56 | -430484 |
| all momentum | 7539 | 14% | -57.1% | -59 to -56 | -431252 |
| control | 8115 | 7% | -18.8% | -20 to -18 | -153059 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 300 | 27% | -41.7% | -48 to -35 | -12546 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7518, 14%) | -19% (8115, 7%) | -12% (77, 26%) | -42% (300, 27%) |
| wide_sl50_tp100 | -57% (7518, 15%) | -19% (8115, 7%) | -10% (77, 31%) | -42% (300, 28%) |
| sl30_tp50 | -60% (7518, 16%) | -19% (8115, 8%) | -16% (77, 32%) | -42% (300, 28%) |
| sl50_tp50 | -60% (7518, 17%) | -19% (8115, 8%) | -15% (77, 38%) | -42% (300, 29%) |
| no_stop_tp100 | -57% (7518, 15%) | -19% (8115, 8%) | -10% (77, 31%) | -42% (300, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 221852. Outcomes:

- missed_window: 137426
- low_liquidity: 42597
- proven_liquidity_gone: 19938
- no_momentum: 8172
- research_failed: 7512
- simulated failed buy: 2808
- proven_low_volume: 2564
- proven: 300
- proven_price_collapsed_or_parabolic: 293
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1684 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
