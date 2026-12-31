# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T10:40:09Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 25. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7408 | 14% | -57.5% | -59 to -56 | -426759 |
| all momentum | 7446 | 14% | -57.3% | -59 to -56 | -427527 |
| control | 8015 | 7% | -18.7% | -20 to -18 | -150413 |
| dip buy | 76 | 26% | -12.4% | -26 to 1 | -945 |
| proven pools | 295 | 27% | -42.1% | -49 to -35 | -12454 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7425, 14%) | -19% (8015, 7%) | -12% (76, 26%) | -42% (295, 27%) |
| wide_sl50_tp100 | -57% (7425, 15%) | -19% (8015, 8%) | -10% (76, 32%) | -43% (295, 27%) |
| sl30_tp50 | -60% (7425, 16%) | -19% (8015, 8%) | -17% (76, 33%) | -43% (295, 27%) |
| sl50_tp50 | -60% (7425, 17%) | -19% (8015, 8%) | -15% (76, 38%) | -43% (295, 28%) |
| no_stop_tp100 | -57% (7425, 15%) | -19% (8015, 8%) | -10% (76, 32%) | -42% (295, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 217595. Outcomes:

- missed_window: 134689
- low_liquidity: 41723
- proven_liquidity_gone: 19564
- no_momentum: 8068
- research_failed: 7422
- simulated failed buy: 2781
- proven_low_volume: 2529
- proven: 296
- proven_price_collapsed_or_parabolic: 282
- proven_no_uptrend: 126
- dip: 77
- research_passed: 38

Warning: 1672 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
