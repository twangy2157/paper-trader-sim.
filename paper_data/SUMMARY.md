# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T03:40:47Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7047 | 14% | -57.8% | -59 to -56 | -408244 |
| all momentum | 7085 | 14% | -57.6% | -59 to -56 | -409012 |
| control | 7668 | 7% | -18.6% | -19 to -18 | -143255 |
| dip buy | 73 | 27% | -10.5% | -24 to 3 | -773 |
| proven pools | 272 | 25% | -42.1% | -49 to -35 | -11483 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7064, 14%) | -19% (7668, 7%) | -11% (73, 27%) | -42% (272, 25%) |
| wide_sl50_tp100 | -58% (7064, 15%) | -19% (7668, 8%) | -9% (73, 32%) | -43% (272, 26%) |
| sl30_tp50 | -60% (7064, 15%) | -19% (7668, 8%) | -15% (73, 34%) | -43% (272, 26%) |
| sl50_tp50 | -60% (7064, 17%) | -19% (7668, 8%) | -15% (73, 38%) | -43% (272, 27%) |
| no_stop_tp100 | -57% (7064, 15%) | -19% (7668, 8%) | -10% (73, 32%) | -43% (272, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 203248. Outcomes:

- missed_window: 125612
- low_liquidity: 38685
- proven_liquidity_gone: 18293
- no_momentum: 7721
- research_failed: 7051
- simulated failed buy: 2667
- proven_low_volume: 2441
- proven: 275
- proven_price_collapsed_or_parabolic: 269
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1596 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
