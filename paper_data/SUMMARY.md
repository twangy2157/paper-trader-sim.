# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T07:04:34Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 24. Pools on watchlist: 50.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6926 | 13% | -58.3% | -60 to -57 | -404276 |
| all momentum | 6964 | 14% | -58.1% | -59 to -57 | -405044 |
| control | 7546 | 7% | -18.7% | -20 to -18 | -141677 |
| dip buy | 69 | 28% | -11.2% | -25 to 3 | -779 |
| proven pools | 263 | 25% | -42.4% | -49 to -36 | -11175 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6943, 14%) | -19% (7546, 7%) | -11% (69, 28%) | -42% (263, 25%) |
| wide_sl50_tp100 | -58% (6943, 15%) | -19% (7546, 8%) | -9% (69, 32%) | -43% (263, 25%) |
| sl30_tp50 | -61% (6943, 15%) | -19% (7546, 8%) | -15% (69, 35%) | -43% (263, 25%) |
| sl50_tp50 | -61% (6943, 17%) | -19% (7546, 8%) | -14% (69, 39%) | -43% (263, 26%) |
| no_stop_tp100 | -58% (6943, 15%) | -19% (7546, 8%) | -10% (69, 32%) | -43% (263, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 199544. Outcomes:

- missed_window: 123453
- low_liquidity: 37892
- proven_liquidity_gone: 17853
- no_momentum: 7600
- research_failed: 6938
- simulated failed buy: 2628
- proven_low_volume: 2422
- proven_price_collapsed_or_parabolic: 265
- proven: 264
- proven_no_uptrend: 121
- dip: 70
- research_passed: 38

Warning: 1572 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
