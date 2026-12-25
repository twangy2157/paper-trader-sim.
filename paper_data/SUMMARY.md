# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T06:36:42Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 24. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6592 | 14% | -59.6% | -61 to -58 | -393463 |
| all momentum | 6628 | 14% | -59.4% | -61 to -58 | -394154 |
| control | 7329 | 7% | -18.8% | -20 to -18 | -138086 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 238 | 25% | -41.0% | -48 to -34 | -9779 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6607, 14%) | -19% (7329, 7%) | -13% (68, 26%) | -41% (238, 25%) |
| wide_sl50_tp100 | -59% (6607, 15%) | -19% (7329, 8%) | -11% (68, 31%) | -42% (238, 25%) |
| sl30_tp50 | -62% (6607, 16%) | -19% (7329, 8%) | -16% (68, 34%) | -41% (238, 26%) |
| sl50_tp50 | -62% (6607, 17%) | -19% (7329, 8%) | -15% (68, 38%) | -42% (238, 26%) |
| no_stop_tp100 | -59% (6607, 15%) | -19% (7329, 8%) | -12% (68, 31%) | -42% (238, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 191394. Outcomes:

- missed_window: 118215
- low_liquidity: 36538
- proven_liquidity_gone: 17093
- no_momentum: 7381
- research_failed: 6606
- simulated failed buy: 2536
- proven_low_volume: 2313
- proven_price_collapsed_or_parabolic: 254
- proven: 240
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1535 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
