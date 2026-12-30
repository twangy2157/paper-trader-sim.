# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T01:52:43Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 14. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7246 | 14% | -57.7% | -59 to -56 | -418458 |
| all momentum | 7284 | 14% | -57.5% | -59 to -56 | -419226 |
| control | 7843 | 7% | -18.6% | -19 to -18 | -146904 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -806 |
| proven pools | 284 | 25% | -42.9% | -49 to -36 | -12196 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7263, 14%) | -19% (7843, 7%) | -11% (74, 27%) | -43% (284, 25%) |
| wide_sl50_tp100 | -57% (7263, 15%) | -19% (7843, 8%) | -8% (74, 32%) | -43% (284, 26%) |
| sl30_tp50 | -60% (7263, 16%) | -19% (7843, 8%) | -15% (74, 34%) | -44% (284, 26%) |
| sl50_tp50 | -60% (7263, 17%) | -19% (7843, 9%) | -14% (74, 39%) | -44% (284, 27%) |
| no_stop_tp100 | -57% (7263, 15%) | -19% (7843, 8%) | -9% (74, 32%) | -43% (284, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 209898. Outcomes:

- missed_window: 129710
- low_liquidity: 40162
- proven_liquidity_gone: 18888
- no_momentum: 7890
- research_failed: 7256
- simulated failed buy: 2721
- proven_low_volume: 2477
- proven: 285
- proven_price_collapsed_or_parabolic: 273
- proven_no_uptrend: 124
- dip: 74
- research_passed: 38

Warning: 1630 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
