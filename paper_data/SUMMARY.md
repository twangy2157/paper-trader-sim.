# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T11:01:31Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 15. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7415 | 14% | -57.5% | -59 to -56 | -427048 |
| all momentum | 7453 | 14% | -57.3% | -59 to -56 | -427816 |
| control | 8019 | 7% | -18.7% | -19 to -18 | -150443 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 295 | 27% | -42.1% | -49 to -35 | -12454 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7432, 14%) | -19% (8019, 7%) | -12% (77, 26%) | -42% (295, 27%) |
| wide_sl50_tp100 | -57% (7432, 15%) | -19% (8019, 8%) | -10% (77, 31%) | -43% (295, 27%) |
| sl30_tp50 | -60% (7432, 16%) | -19% (8019, 8%) | -16% (77, 32%) | -43% (295, 27%) |
| sl50_tp50 | -60% (7432, 17%) | -19% (8019, 8%) | -15% (77, 38%) | -43% (295, 28%) |
| no_stop_tp100 | -57% (7432, 15%) | -19% (8019, 8%) | -10% (77, 31%) | -42% (295, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 217669. Outcomes:

- missed_window: 134736
- low_liquidity: 41735
- proven_liquidity_gone: 19576
- no_momentum: 8070
- research_failed: 7422
- simulated failed buy: 2781
- proven_low_volume: 2530
- proven: 296
- proven_price_collapsed_or_parabolic: 282
- proven_no_uptrend: 126
- dip: 77
- research_passed: 38

Warning: 1672 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
