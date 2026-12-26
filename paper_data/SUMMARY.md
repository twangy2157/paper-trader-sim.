# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T07:06:10Z. Bankroll cash (research-selected trades): 169.79987288382125. Open positions: 27. Pools on watchlist: 55.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6735 | 14% | -59.2% | -61 to -58 | -399279 |
| all momentum | 6772 | 14% | -59.0% | -60 to -57 | -400009 |
| control | 7437 | 7% | -18.7% | -19 to -18 | -139786 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 248 | 25% | -41.5% | -48 to -35 | -10317 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6751, 14%) | -19% (7437, 7%) | -13% (68, 26%) | -42% (248, 25%) |
| wide_sl50_tp100 | -59% (6751, 15%) | -19% (7437, 8%) | -11% (68, 31%) | -42% (248, 26%) |
| sl30_tp50 | -62% (6751, 15%) | -19% (7437, 8%) | -16% (68, 34%) | -42% (248, 26%) |
| sl50_tp50 | -62% (6751, 17%) | -19% (7437, 8%) | -15% (68, 38%) | -42% (248, 27%) |
| no_stop_tp100 | -59% (6751, 15%) | -19% (7437, 8%) | -12% (68, 31%) | -43% (248, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195408. Outcomes:

- missed_window: 120899
- low_liquidity: 37189
- proven_liquidity_gone: 17415
- no_momentum: 7489
- research_failed: 6751
- simulated failed buy: 2573
- proven_low_volume: 2363
- proven_price_collapsed_or_parabolic: 256
- proven: 250
- proven_no_uptrend: 117
- dip: 68
- research_passed: 38

Warning: 1557 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
