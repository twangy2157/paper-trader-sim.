# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T09:05:41Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 13. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5019 | 13% | -62.0% | -64 to -60 | -311656 |
| all momentum | 5049 | 13% | -61.8% | -63 to -60 | -312344 |
| control | 5803 | 7% | -19.4% | -20 to -18 | -113164 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 175 | 26% | -38.9% | -47 to -31 | -6818 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5028, 13%) | -19% (5803, 7%) | -15% (55, 27%) | -39% (175, 26%) |
| wide_sl50_tp100 | -62% (5028, 14%) | -20% (5803, 7%) | -15% (55, 31%) | -39% (175, 27%) |
| sl30_tp50 | -64% (5028, 15%) | -20% (5803, 7%) | -16% (55, 36%) | -39% (175, 27%) |
| sl50_tp50 | -64% (5028, 16%) | -20% (5803, 8%) | -18% (55, 40%) | -39% (175, 27%) |
| no_stop_tp100 | -62% (5028, 15%) | -20% (5803, 7%) | -16% (55, 31%) | -40% (175, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 149491. Outcomes:

- missed_window: 94351
- low_liquidity: 26983
- proven_liquidity_gone: 12802
- no_momentum: 5851
- research_failed: 5026
- simulated failed buy: 2002
- proven_low_volume: 1920
- proven_price_collapsed_or_parabolic: 206
- proven: 177
- proven_no_uptrend: 88
- dip: 55
- research_passed: 30

Warning: 1238 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
