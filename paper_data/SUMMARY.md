# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T16:31:37Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 5. Pools on watchlist: 118.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7433 | 14% | -57.5% | -59 to -56 | -427701 |
| all momentum | 7471 | 14% | -57.3% | -59 to -56 | -428469 |
| control | 8039 | 7% | -18.7% | -19 to -18 | -150840 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 296 | 27% | -42.0% | -48 to -36 | -12443 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7450, 14%) | -19% (8039, 7%) | -12% (77, 26%) | -42% (296, 27%) |
| wide_sl50_tp100 | -57% (7450, 15%) | -19% (8039, 8%) | -10% (77, 31%) | -42% (296, 28%) |
| sl30_tp50 | -60% (7450, 16%) | -19% (8039, 8%) | -16% (77, 32%) | -42% (296, 28%) |
| sl50_tp50 | -60% (7450, 17%) | -19% (8039, 8%) | -15% (77, 38%) | -42% (296, 29%) |
| no_stop_tp100 | -57% (7450, 15%) | -19% (8039, 8%) | -10% (77, 31%) | -42% (296, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 218908. Outcomes:

- missed_window: 135653
- low_liquidity: 41931
- proven_liquidity_gone: 19657
- no_momentum: 8086
- research_failed: 7435
- simulated failed buy: 2787
- proven_low_volume: 2538
- proven: 296
- proven_price_collapsed_or_parabolic: 284
- proven_no_uptrend: 126
- dip: 77
- research_passed: 38

Warning: 1673 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
