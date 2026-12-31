# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T03:49:47Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 14. Pools on watchlist: 101.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7368 | 14% | -57.5% | -59 to -56 | -424618 |
| all momentum | 7406 | 14% | -57.3% | -59 to -56 | -425386 |
| control | 7979 | 7% | -18.7% | -19 to -18 | -149535 |
| dip buy | 76 | 26% | -12.4% | -26 to 1 | -945 |
| proven pools | 293 | 27% | -42.2% | -48 to -36 | -12372 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7385, 14%) | -19% (7979, 7%) | -12% (76, 26%) | -42% (293, 27%) |
| wide_sl50_tp100 | -57% (7385, 15%) | -19% (7979, 8%) | -10% (76, 32%) | -43% (293, 27%) |
| sl30_tp50 | -60% (7385, 16%) | -19% (7979, 8%) | -17% (76, 33%) | -43% (293, 27%) |
| sl50_tp50 | -60% (7385, 17%) | -19% (7979, 8%) | -15% (76, 38%) | -43% (293, 28%) |
| no_stop_tp100 | -57% (7385, 15%) | -19% (7979, 8%) | -10% (76, 32%) | -42% (293, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 215988. Outcomes:

- missed_window: 133750
- low_liquidity: 41352
- proven_liquidity_gone: 19386
- no_momentum: 8026
- research_failed: 7377
- simulated failed buy: 2764
- proven_low_volume: 2517
- proven: 295
- proven_price_collapsed_or_parabolic: 281
- proven_no_uptrend: 126
- dip: 76
- research_passed: 38

Warning: 1656 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
