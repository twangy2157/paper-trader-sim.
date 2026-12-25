# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T03:33:36Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 19. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6577 | 14% | -59.7% | -61 to -58 | -392960 |
| all momentum | 6613 | 14% | -59.4% | -61 to -58 | -393651 |
| control | 7319 | 7% | -18.8% | -20 to -18 | -138091 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 236 | 25% | -40.5% | -48 to -34 | -9578 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6592, 14%) | -19% (7319, 7%) | -13% (68, 26%) | -40% (236, 25%) |
| wide_sl50_tp100 | -59% (6592, 15%) | -19% (7319, 8%) | -11% (68, 31%) | -41% (236, 25%) |
| sl30_tp50 | -62% (6592, 15%) | -19% (7319, 8%) | -16% (68, 34%) | -41% (236, 26%) |
| sl50_tp50 | -62% (6592, 17%) | -19% (7319, 8%) | -15% (68, 38%) | -41% (236, 27%) |
| no_stop_tp100 | -59% (6592, 15%) | -19% (7319, 8%) | -12% (68, 31%) | -42% (236, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 190952. Outcomes:

- missed_window: 117958
- low_liquidity: 36453
- proven_liquidity_gone: 17040
- no_momentum: 7370
- research_failed: 6587
- simulated failed buy: 2529
- proven_low_volume: 2307
- proven_price_collapsed_or_parabolic: 252
- proven: 238
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1532 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
