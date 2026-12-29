# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-29T05:19:40Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 19. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7159 | 14% | -57.7% | -59 to -56 | -413976 |
| all momentum | 7197 | 14% | -57.5% | -59 to -56 | -414744 |
| control | 7775 | 7% | -18.6% | -19 to -18 | -145603 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 279 | 25% | -42.5% | -49 to -36 | -11891 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7176, 14%) | -19% (7775, 7%) | -11% (74, 27%) | -43% (279, 25%) |
| wide_sl50_tp100 | -57% (7176, 15%) | -19% (7775, 8%) | -8% (74, 32%) | -43% (279, 26%) |
| sl30_tp50 | -60% (7176, 16%) | -19% (7775, 8%) | -15% (74, 34%) | -43% (279, 26%) |
| sl50_tp50 | -60% (7176, 17%) | -19% (7775, 9%) | -14% (74, 39%) | -43% (279, 27%) |
| no_stop_tp100 | -57% (7176, 15%) | -19% (7775, 8%) | -9% (74, 32%) | -43% (279, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 207143. Outcomes:

- missed_window: 127924
- low_liquidity: 39596
- proven_liquidity_gone: 18678
- no_momentum: 7821
- research_failed: 7174
- simulated failed buy: 2705
- proven_low_volume: 2458
- proven: 281
- proven_price_collapsed_or_parabolic: 271
- proven_no_uptrend: 123
- dip: 74
- research_passed: 38

Warning: 1623 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
