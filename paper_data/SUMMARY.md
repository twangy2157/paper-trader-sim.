# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T16:43:41Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 11. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5091 | 13% | -61.8% | -64 to -60 | -315209 |
| all momentum | 5121 | 13% | -61.6% | -63 to -60 | -315898 |
| control | 5866 | 7% | -19.5% | -20 to -19 | -114687 |
| dip buy | 57 | 26% | -15.2% | -30 to 1 | -872 |
| proven pools | 178 | 26% | -39.1% | -46 to -31 | -6974 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5100, 13%) | -19% (5866, 7%) | -15% (57, 26%) | -39% (178, 26%) |
| wide_sl50_tp100 | -61% (5100, 14%) | -20% (5866, 7%) | -15% (57, 30%) | -39% (178, 26%) |
| sl30_tp50 | -64% (5100, 15%) | -20% (5866, 8%) | -17% (57, 35%) | -39% (178, 26%) |
| sl50_tp50 | -64% (5100, 16%) | -20% (5866, 8%) | -18% (57, 39%) | -39% (178, 27%) |
| no_stop_tp100 | -61% (5100, 15%) | -20% (5866, 7%) | -16% (57, 30%) | -39% (178, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 151711. Outcomes:

- missed_window: 95785
- low_liquidity: 27510
- proven_liquidity_gone: 12892
- no_momentum: 5915
- research_failed: 5094
- simulated failed buy: 2026
- proven_low_volume: 1925
- proven_price_collapsed_or_parabolic: 208
- proven: 180
- proven_no_uptrend: 88
- dip: 58
- research_passed: 30

Warning: 1254 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
