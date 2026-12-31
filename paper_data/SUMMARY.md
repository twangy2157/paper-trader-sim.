# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T17:46:23Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 5. Pools on watchlist: 89.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7438 | 14% | -57.5% | -59 to -56 | -428103 |
| all momentum | 7476 | 14% | -57.3% | -59 to -56 | -428871 |
| control | 8043 | 7% | -18.7% | -19 to -18 | -151055 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 296 | 27% | -42.0% | -48 to -36 | -12443 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7455, 14%) | -19% (8043, 7%) | -12% (77, 26%) | -42% (296, 27%) |
| wide_sl50_tp100 | -57% (7455, 15%) | -19% (8043, 8%) | -10% (77, 31%) | -42% (296, 28%) |
| sl30_tp50 | -60% (7455, 16%) | -19% (8043, 8%) | -16% (77, 32%) | -42% (296, 28%) |
| sl50_tp50 | -60% (7455, 17%) | -19% (8043, 8%) | -15% (77, 38%) | -42% (296, 29%) |
| no_stop_tp100 | -57% (7455, 15%) | -19% (8043, 8%) | -10% (77, 31%) | -42% (296, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 219581. Outcomes:

- missed_window: 136163
- low_liquidity: 42042
- proven_liquidity_gone: 19697
- no_momentum: 8091
- research_failed: 7439
- simulated failed buy: 2788
- proven_low_volume: 2540
- proven: 296
- proven_price_collapsed_or_parabolic: 284
- proven_no_uptrend: 126
- dip: 77
- research_passed: 38

Warning: 1673 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
