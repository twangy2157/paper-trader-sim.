# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T00:25:39Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 6. Pools on watchlist: 77.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7239 | 14% | -57.7% | -59 to -56 | -418689 |
| all momentum | 7277 | 14% | -57.6% | -59 to -56 | -419457 |
| control | 7839 | 7% | -18.6% | -19 to -18 | -146802 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -806 |
| proven pools | 284 | 25% | -42.9% | -49 to -36 | -12196 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7256, 14%) | -19% (7839, 7%) | -11% (74, 27%) | -43% (284, 25%) |
| wide_sl50_tp100 | -57% (7256, 15%) | -19% (7839, 8%) | -8% (74, 32%) | -43% (284, 26%) |
| sl30_tp50 | -60% (7256, 15%) | -19% (7839, 8%) | -15% (74, 34%) | -44% (284, 26%) |
| sl50_tp50 | -60% (7256, 17%) | -19% (7839, 9%) | -14% (74, 39%) | -44% (284, 27%) |
| no_stop_tp100 | -57% (7256, 15%) | -19% (7839, 8%) | -9% (74, 32%) | -43% (284, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 209487. Outcomes:

- missed_window: 129422
- low_liquidity: 40093
- proven_liquidity_gone: 18859
- no_momentum: 7886
- research_failed: 7242
- simulated failed buy: 2719
- proven_low_volume: 2473
- proven: 284
- proven_price_collapsed_or_parabolic: 273
- proven_no_uptrend: 124
- dip: 74
- research_passed: 38

Warning: 1629 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
