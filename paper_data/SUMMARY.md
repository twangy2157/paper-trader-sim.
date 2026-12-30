# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T19:15:14Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 12. Pools on watchlist: 87.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7345 | 14% | -57.5% | -59 to -56 | -423204 |
| all momentum | 7383 | 14% | -57.3% | -59 to -56 | -423972 |
| control | 7953 | 7% | -18.7% | -19 to -18 | -149061 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 290 | 26% | -42.3% | -49 to -36 | -12282 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7362, 14%) | -19% (7953, 7%) | -11% (75, 27%) | -42% (290, 26%) |
| wide_sl50_tp100 | -57% (7362, 15%) | -19% (7953, 8%) | -8% (75, 32%) | -43% (290, 27%) |
| sl30_tp50 | -60% (7362, 16%) | -19% (7953, 8%) | -15% (75, 33%) | -43% (290, 27%) |
| sl50_tp50 | -60% (7362, 17%) | -19% (7953, 8%) | -14% (75, 39%) | -43% (290, 28%) |
| no_stop_tp100 | -57% (7362, 15%) | -19% (7953, 8%) | -9% (75, 32%) | -42% (290, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 214151. Outcomes:

- missed_window: 132467
- low_liquidity: 40983
- proven_liquidity_gone: 19278
- no_momentum: 8004
- research_failed: 7348
- simulated failed buy: 2756
- proven_low_volume: 2504
- proven: 292
- proven_price_collapsed_or_parabolic: 280
- proven_no_uptrend: 126
- dip: 75
- research_passed: 38

Warning: 1651 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
