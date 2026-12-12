# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T09:25:50Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 26. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5214 | 13% | -61.3% | -63 to -60 | -320317 |
| all momentum | 5244 | 13% | -61.1% | -63 to -59 | -321006 |
| control | 5964 | 7% | -19.5% | -20 to -19 | -116591 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 183 | 25% | -40.2% | -48 to -33 | -7379 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5223, 13%) | -19% (5964, 7%) | -13% (61, 28%) | -40% (183, 25%) |
| wide_sl50_tp100 | -61% (5223, 15%) | -20% (5964, 7%) | -11% (61, 33%) | -40% (183, 26%) |
| sl30_tp50 | -64% (5223, 15%) | -20% (5964, 8%) | -16% (61, 36%) | -40% (183, 26%) |
| sl50_tp50 | -64% (5223, 17%) | -20% (5964, 8%) | -15% (61, 41%) | -41% (183, 26%) |
| no_stop_tp100 | -61% (5223, 15%) | -20% (5964, 7%) | -12% (61, 33%) | -40% (183, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 154016. Outcomes:

- missed_window: 96950
- low_liquidity: 28108
- proven_liquidity_gone: 13115
- no_momentum: 6019
- research_failed: 5227
- simulated failed buy: 2063
- proven_low_volume: 1957
- proven_price_collapsed_or_parabolic: 211
- proven: 185
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1272 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
