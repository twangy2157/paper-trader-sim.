# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T03:03:46Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 19. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6911 | 13% | -58.4% | -60 to -57 | -404028 |
| all momentum | 6949 | 14% | -58.2% | -60 to -57 | -404796 |
| control | 7534 | 7% | -18.7% | -20 to -18 | -141544 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 261 | 25% | -42.2% | -49 to -36 | -11041 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6928, 14%) | -19% (7534, 7%) | -13% (68, 26%) | -42% (261, 25%) |
| wide_sl50_tp100 | -58% (6928, 15%) | -19% (7534, 8%) | -11% (68, 31%) | -43% (261, 25%) |
| sl30_tp50 | -61% (6928, 15%) | -19% (7534, 8%) | -16% (68, 34%) | -43% (261, 26%) |
| sl50_tp50 | -61% (6928, 17%) | -19% (7534, 8%) | -15% (68, 38%) | -43% (261, 26%) |
| no_stop_tp100 | -58% (6928, 15%) | -19% (7534, 8%) | -12% (68, 31%) | -43% (261, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 199030. Outcomes:

- missed_window: 123132
- low_liquidity: 37806
- proven_liquidity_gone: 17796
- no_momentum: 7583
- research_failed: 6922
- simulated failed buy: 2622
- proven_low_volume: 2414
- proven_price_collapsed_or_parabolic: 264
- proven: 263
- proven_no_uptrend: 121
- dip: 69
- research_passed: 38

Warning: 1572 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
