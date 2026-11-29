# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T11:30:43Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 24. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4158 | 12% | -64.5% | -66 to -63 | -268500 |
| all momentum | 4183 | 12% | -64.2% | -66 to -62 | -268996 |
| control | 4978 | 6% | -19.4% | -20 to -18 | -96969 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4162, 12%) | -19% (4978, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4162, 13%) | -20% (4978, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4162, 14%) | -20% (4978, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4162, 15%) | -20% (4978, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4162, 14%) | -20% (4978, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 131612. Outcomes:

- missed_window: 84281
- low_liquidity: 23015
- proven_liquidity_gone: 11265
- no_momentum: 5036
- research_failed: 4168
- simulated failed buy: 1702
- proven_low_volume: 1675
- proven_price_collapsed_or_parabolic: 177
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1050 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
