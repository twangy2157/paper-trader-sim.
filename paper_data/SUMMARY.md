# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-29T03:18:51Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 20. Pools on watchlist: 53.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7135 | 14% | -57.8% | -59 to -56 | -413136 |
| all momentum | 7173 | 14% | -57.6% | -59 to -56 | -413904 |
| control | 7765 | 7% | -18.6% | -19 to -18 | -145377 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 279 | 25% | -42.5% | -49 to -36 | -11891 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7152, 14%) | -19% (7765, 7%) | -11% (74, 27%) | -43% (279, 25%) |
| wide_sl50_tp100 | -57% (7152, 15%) | -19% (7765, 8%) | -8% (74, 32%) | -43% (279, 26%) |
| sl30_tp50 | -60% (7152, 15%) | -19% (7765, 8%) | -15% (74, 34%) | -43% (279, 26%) |
| sl50_tp50 | -60% (7152, 17%) | -19% (7765, 8%) | -14% (74, 39%) | -43% (279, 27%) |
| no_stop_tp100 | -57% (7152, 15%) | -19% (7765, 8%) | -9% (74, 32%) | -43% (279, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 206658. Outcomes:

- missed_window: 127644
- low_liquidity: 39487
- proven_liquidity_gone: 18624
- no_momentum: 7815
- research_failed: 7149
- simulated failed buy: 2700
- proven_low_volume: 2455
- proven: 279
- proven_price_collapsed_or_parabolic: 271
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1621 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
