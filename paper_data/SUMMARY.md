# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-14T12:53:55Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 10. Pools on watchlist: 26.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5412 | 13% | -61.1% | -63 to -60 | -331392 |
| all momentum | 5443 | 13% | -60.9% | -63 to -59 | -332035 |
| control | 6111 | 7% | -19.4% | -20 to -18 | -118965 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5422, 13%) | -19% (6111, 7%) | -13% (61, 28%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5422, 15%) | -20% (6111, 7%) | -11% (61, 33%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5422, 15%) | -20% (6111, 8%) | -16% (61, 36%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5422, 17%) | -20% (6111, 8%) | -15% (61, 41%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5422, 15%) | -20% (6111, 7%) | -12% (61, 33%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 157353. Outcomes:

- missed_window: 98563
- low_liquidity: 29046
- proven_liquidity_gone: 13453
- no_momentum: 6162
- research_failed: 5415
- simulated failed buy: 2124
- proven_low_volume: 2002
- proven_price_collapsed_or_parabolic: 214
- proven: 190
- proven_no_uptrend: 92
- dip: 61
- research_passed: 31

Warning: 1305 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
