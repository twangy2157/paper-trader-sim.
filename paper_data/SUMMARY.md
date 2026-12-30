# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T03:51:10Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 12. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7262 | 14% | -57.7% | -59 to -56 | -419570 |
| all momentum | 7300 | 14% | -57.5% | -59 to -56 | -420338 |
| control | 7852 | 7% | -18.6% | -19 to -18 | -146928 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 284 | 25% | -42.9% | -49 to -36 | -12196 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7279, 14%) | -19% (7852, 7%) | -11% (75, 27%) | -43% (284, 25%) |
| wide_sl50_tp100 | -57% (7279, 15%) | -19% (7852, 8%) | -8% (75, 32%) | -43% (284, 26%) |
| sl30_tp50 | -60% (7279, 16%) | -19% (7852, 8%) | -15% (75, 33%) | -44% (284, 26%) |
| sl50_tp50 | -60% (7279, 17%) | -19% (7852, 9%) | -14% (75, 39%) | -44% (284, 27%) |
| no_stop_tp100 | -57% (7279, 15%) | -19% (7852, 8%) | -9% (75, 32%) | -43% (284, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 210433. Outcomes:

- missed_window: 130018
- low_liquidity: 40309
- proven_liquidity_gone: 18938
- no_momentum: 7902
- research_failed: 7265
- simulated failed buy: 2722
- proven_low_volume: 2479
- proven: 287
- proven_price_collapsed_or_parabolic: 275
- proven_no_uptrend: 125
- dip: 75
- research_passed: 38

Warning: 1630 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
