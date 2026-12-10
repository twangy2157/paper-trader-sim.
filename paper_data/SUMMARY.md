# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T00:22:27Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 15. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5049 | 13% | -61.9% | -64 to -60 | -312870 |
| all momentum | 5079 | 13% | -61.6% | -63 to -60 | -313559 |
| control | 5820 | 7% | -19.5% | -20 to -18 | -113798 |
| dip buy | 56 | 27% | -15.3% | -31 to 1 | -859 |
| proven pools | 177 | 26% | -39.0% | -47 to -31 | -6921 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5058, 13%) | -19% (5820, 7%) | -15% (56, 27%) | -39% (177, 26%) |
| wide_sl50_tp100 | -62% (5058, 14%) | -20% (5820, 7%) | -15% (56, 30%) | -39% (177, 27%) |
| sl30_tp50 | -64% (5058, 15%) | -20% (5820, 7%) | -17% (56, 36%) | -39% (177, 27%) |
| sl50_tp50 | -64% (5058, 16%) | -20% (5820, 8%) | -18% (56, 39%) | -39% (177, 27%) |
| no_stop_tp100 | -61% (5058, 15%) | -20% (5820, 7%) | -16% (56, 30%) | -40% (177, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 150734. Outcomes:

- missed_window: 95219
- low_liquidity: 27271
- proven_liquidity_gone: 12824
- no_momentum: 5871
- research_failed: 5056
- simulated failed buy: 2014
- proven_low_volume: 1921
- proven_price_collapsed_or_parabolic: 206
- proven: 178
- proven_no_uptrend: 88
- dip: 56
- research_passed: 30

Warning: 1246 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
