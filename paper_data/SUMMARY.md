# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T08:29:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 22. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7505 | 14% | -57.3% | -59 to -56 | -430623 |
| all momentum | 7543 | 14% | -57.1% | -59 to -56 | -431391 |
| control | 8120 | 7% | -18.8% | -20 to -18 | -153082 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 300 | 27% | -41.7% | -48 to -35 | -12546 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7522, 14%) | -19% (8120, 7%) | -12% (77, 26%) | -42% (300, 27%) |
| wide_sl50_tp100 | -57% (7522, 15%) | -19% (8120, 7%) | -10% (77, 31%) | -42% (300, 28%) |
| sl30_tp50 | -60% (7522, 16%) | -19% (8120, 8%) | -16% (77, 32%) | -42% (300, 28%) |
| sl50_tp50 | -60% (7522, 17%) | -19% (8120, 8%) | -15% (77, 38%) | -42% (300, 29%) |
| no_stop_tp100 | -57% (7522, 15%) | -19% (8120, 8%) | -10% (77, 31%) | -42% (300, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 221922. Outcomes:

- missed_window: 137462
- low_liquidity: 42617
- proven_liquidity_gone: 19944
- no_momentum: 8177
- research_failed: 7514
- simulated failed buy: 2809
- proven_low_volume: 2564
- proven: 300
- proven_price_collapsed_or_parabolic: 293
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1685 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
