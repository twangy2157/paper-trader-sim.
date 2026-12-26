# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T07:38:46Z. Bankroll cash (research-selected trades): 169.79987288382125. Open positions: 30. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6742 | 13% | -59.2% | -61 to -58 | -399505 |
| all momentum | 6779 | 14% | -59.0% | -60 to -58 | -400236 |
| control | 7440 | 7% | -18.7% | -20 to -18 | -139996 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 248 | 25% | -41.5% | -48 to -35 | -10317 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6758, 14%) | -19% (7440, 7%) | -13% (68, 26%) | -42% (248, 25%) |
| wide_sl50_tp100 | -59% (6758, 15%) | -19% (7440, 8%) | -11% (68, 31%) | -42% (248, 26%) |
| sl30_tp50 | -62% (6758, 15%) | -19% (7440, 8%) | -16% (68, 34%) | -42% (248, 26%) |
| sl50_tp50 | -62% (6758, 17%) | -19% (7440, 8%) | -15% (68, 38%) | -42% (248, 27%) |
| no_stop_tp100 | -59% (6758, 15%) | -19% (7440, 8%) | -12% (68, 31%) | -43% (248, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195533. Outcomes:

- missed_window: 120970
- low_liquidity: 37222
- proven_liquidity_gone: 17419
- no_momentum: 7498
- research_failed: 6755
- simulated failed buy: 2575
- proven_low_volume: 2365
- proven_price_collapsed_or_parabolic: 256
- proven: 250
- proven_no_uptrend: 117
- dip: 68
- research_passed: 38

Warning: 1558 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
