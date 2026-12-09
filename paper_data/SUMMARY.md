# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T05:36:08Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 33. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4974 | 13% | -62.0% | -64 to -60 | -309061 |
| all momentum | 5004 | 13% | -61.8% | -64 to -60 | -309750 |
| control | 5768 | 7% | -19.5% | -20 to -18 | -112708 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4983, 13%) | -19% (5768, 7%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (4983, 14%) | -20% (5768, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -64% (4983, 15%) | -20% (5768, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (4983, 16%) | -20% (5768, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (4983, 15%) | -20% (5768, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 148840. Outcomes:

- missed_window: 93992
- low_liquidity: 26869
- proven_liquidity_gone: 12714
- no_momentum: 5826
- research_failed: 4993
- simulated failed buy: 1995
- proven_low_volume: 1908
- proven_price_collapsed_or_parabolic: 203
- proven: 171
- proven_no_uptrend: 84
- dip: 55
- research_passed: 30

Warning: 1233 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
