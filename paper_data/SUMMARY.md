# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-13T15:37:10Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 9. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5329 | 13% | -61.1% | -63 to -59 | -326000 |
| all momentum | 5359 | 14% | -60.9% | -62 to -59 | -326688 |
| control | 6048 | 7% | -19.3% | -20 to -18 | -117191 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 189 | 25% | -40.8% | -48 to -33 | -7733 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5338, 14%) | -19% (6048, 7%) | -13% (61, 28%) | -41% (189, 25%) |
| wide_sl50_tp100 | -61% (5338, 15%) | -19% (6048, 7%) | -11% (61, 33%) | -41% (189, 25%) |
| sl30_tp50 | -64% (5338, 15%) | -19% (6048, 8%) | -16% (61, 36%) | -41% (189, 25%) |
| sl50_tp50 | -63% (5338, 17%) | -20% (6048, 8%) | -15% (61, 41%) | -41% (189, 26%) |
| no_stop_tp100 | -61% (5338, 15%) | -20% (6048, 7%) | -12% (61, 33%) | -41% (189, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 155709. Outcomes:

- missed_window: 97703
- low_liquidity: 28635
- proven_liquidity_gone: 13278
- no_momentum: 6097
- research_failed: 5333
- simulated failed buy: 2100
- proven_low_volume: 1977
- proven_price_collapsed_or_parabolic: 214
- proven: 189
- proven_no_uptrend: 92
- dip: 61
- research_passed: 30

Warning: 1294 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
