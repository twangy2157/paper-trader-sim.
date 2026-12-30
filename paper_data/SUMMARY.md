# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T23:38:16Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 10. Pools on watchlist: 59.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7347 | 14% | -57.5% | -59 to -56 | -423406 |
| all momentum | 7385 | 14% | -57.3% | -59 to -56 | -424174 |
| control | 7958 | 7% | -18.7% | -19 to -18 | -149121 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 292 | 26% | -42.3% | -49 to -36 | -12381 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7364, 14%) | -19% (7958, 7%) | -11% (75, 27%) | -42% (292, 26%) |
| wide_sl50_tp100 | -57% (7364, 15%) | -19% (7958, 8%) | -8% (75, 32%) | -43% (292, 27%) |
| sl30_tp50 | -60% (7364, 16%) | -19% (7958, 8%) | -15% (75, 33%) | -43% (292, 27%) |
| sl50_tp50 | -60% (7364, 17%) | -19% (7958, 8%) | -14% (75, 39%) | -43% (292, 28%) |
| no_stop_tp100 | -57% (7364, 15%) | -19% (7958, 8%) | -9% (75, 32%) | -42% (292, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 214366. Outcomes:

- missed_window: 132627
- low_liquidity: 41009
- proven_liquidity_gone: 19295
- no_momentum: 8008
- research_failed: 7351
- simulated failed buy: 2757
- proven_low_volume: 2508
- proven: 292
- proven_price_collapsed_or_parabolic: 280
- proven_no_uptrend: 126
- dip: 75
- research_passed: 38

Warning: 1652 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
