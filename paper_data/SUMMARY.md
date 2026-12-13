# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-13T17:43:53Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 16. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5344 | 13% | -61.1% | -63 to -59 | -326814 |
| all momentum | 5375 | 14% | -60.8% | -63 to -59 | -327457 |
| control | 6060 | 7% | -19.3% | -20 to -18 | -117301 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 189 | 25% | -40.8% | -48 to -33 | -7733 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5354, 14%) | -19% (6060, 7%) | -13% (61, 28%) | -41% (189, 25%) |
| wide_sl50_tp100 | -61% (5354, 15%) | -19% (6060, 7%) | -11% (61, 33%) | -41% (189, 25%) |
| sl30_tp50 | -64% (5354, 15%) | -19% (6060, 8%) | -16% (61, 36%) | -41% (189, 25%) |
| sl50_tp50 | -63% (5354, 17%) | -20% (6060, 8%) | -15% (61, 41%) | -41% (189, 26%) |
| no_stop_tp100 | -61% (5354, 15%) | -20% (6060, 7%) | -12% (61, 33%) | -41% (189, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 156154. Outcomes:

- missed_window: 97934
- low_liquidity: 28751
- proven_liquidity_gone: 13331
- no_momentum: 6109
- research_failed: 5354
- simulated failed buy: 2103
- proven_low_volume: 1984
- proven_price_collapsed_or_parabolic: 214
- proven: 190
- proven_no_uptrend: 92
- dip: 61
- research_passed: 31

Warning: 1296 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
