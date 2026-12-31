# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T15:27:35Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 15. Pools on watchlist: 106.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7425 | 14% | -57.5% | -59 to -56 | -427445 |
| all momentum | 7463 | 14% | -57.3% | -59 to -56 | -428213 |
| control | 8032 | 7% | -18.7% | -20 to -18 | -150703 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 296 | 27% | -42.0% | -48 to -36 | -12443 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7442, 14%) | -19% (8032, 7%) | -12% (77, 26%) | -42% (296, 27%) |
| wide_sl50_tp100 | -57% (7442, 15%) | -19% (8032, 8%) | -10% (77, 31%) | -42% (296, 28%) |
| sl30_tp50 | -60% (7442, 16%) | -19% (8032, 8%) | -16% (77, 32%) | -42% (296, 28%) |
| sl50_tp50 | -60% (7442, 17%) | -19% (8032, 8%) | -15% (77, 38%) | -42% (296, 29%) |
| no_stop_tp100 | -57% (7442, 15%) | -19% (8032, 8%) | -10% (77, 31%) | -42% (296, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 218289. Outcomes:

- missed_window: 135162
- low_liquidity: 41831
- proven_liquidity_gone: 19636
- no_momentum: 8083
- research_failed: 7433
- simulated failed buy: 2786
- proven_low_volume: 2537
- proven: 296
- proven_price_collapsed_or_parabolic: 284
- proven_no_uptrend: 126
- dip: 77
- research_passed: 38

Warning: 1672 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
