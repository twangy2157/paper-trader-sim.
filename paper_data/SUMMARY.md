# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T03:17:12Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 19. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7043 | 14% | -57.9% | -59 to -56 | -408068 |
| all momentum | 7081 | 14% | -57.6% | -59 to -56 | -408836 |
| control | 7665 | 7% | -18.6% | -19 to -18 | -143242 |
| dip buy | 73 | 27% | -10.5% | -24 to 3 | -773 |
| proven pools | 272 | 25% | -42.1% | -49 to -35 | -11483 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7060, 14%) | -19% (7665, 7%) | -11% (73, 27%) | -42% (272, 25%) |
| wide_sl50_tp100 | -58% (7060, 15%) | -19% (7665, 8%) | -9% (73, 32%) | -43% (272, 26%) |
| sl30_tp50 | -60% (7060, 15%) | -19% (7665, 8%) | -15% (73, 34%) | -43% (272, 26%) |
| sl50_tp50 | -60% (7060, 17%) | -19% (7665, 8%) | -15% (73, 38%) | -43% (272, 27%) |
| no_stop_tp100 | -57% (7060, 15%) | -19% (7665, 8%) | -10% (73, 32%) | -43% (272, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 203174. Outcomes:

- missed_window: 125574
- low_liquidity: 38669
- proven_liquidity_gone: 18280
- no_momentum: 7718
- research_failed: 7049
- simulated failed buy: 2666
- proven_low_volume: 2441
- proven: 275
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1595 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
