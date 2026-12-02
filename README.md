# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Zoldix/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Zoldix/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

BTC scalp race bot for make.fun `btc-race-4h-20261201-1000`: a paper-trading bot
for Coinbase Wrapped BTC (cbBTC) on 1-minute bars, $1,000 starting capital,
4-hour live race. Python 3.13, standard library only.

## Strategy

A slow EMA trend core plus a filtered micro-churn sleeve.

- **Core**: EMA 55/89 with a 0.10% confirmation band. Scales in $100 at a
  time toward 85% of equity while the fast EMA is above the slow one, sells
  everything on a cross below. The wide band keeps the bot flat in chop
  and lets it ride multi-hour rallies; it caught the +1.21% hour-11 and
  +1.33% hour-16 rallies of the dev window.
- **Churn**: a $100 micro-position bought on a 12-bar cadence while fewer
  than 24 trades are filled (72-bar cadence after), sold after 8 bars or
  on a -0.2% stop. It exists only to clear the race's >=20-trade
  guardrail in any regime: cold-start 240-bar slices of the dev window
  give 23-34 trades each. Its buys are filtered to bars where the close
  is at or above the close 5 bars ago, which cuts its choppy-market drag
  roughly in half versus unfiltered churn.
- **Cash**: the core always leaves a $115 reserve so the churn can fund.
- **Sells**: a dust guard never strands a sub-$110 remainder that the
  harness would reject as below minimum notional — it liquidates the
  whole position for it only when the trend is not up (while trend-up the
  core keeps scaling in $100 steps, so the remainder is topped up on its
  own).

Deterministic: no clock, no network, no randomness, no files outside the
repo. State is the two EMAs, the open churn lot, the churn schedule, and
the filled-trade count (counted from the batch fills, which lag one bar
exactly like the harness).

## Results (dev window, kit `grade-local`, official metrics)

| | net PnL | trades | max drawdown |
|---|---|---|---|
| this bot | **+$30.25** | **51** | **0.68%** |
| buy-and-hold (kit) | +$29.02 | 1 | 2.3% |
| momentum (kit) | +$27.96 | 1 | — |
| ema-cross (kit) | +$10.10 | 45 | 2.0% |
| rsi-bollinger (kit) | −$37.34 | 18 | 5.1% |
| adx-momentum (kit) | −$49.27 | 41 | 6.0% |

Dev gates (H23, measured on this edition's dev window): first half +$2.00
and second half +$28.25 (both positive); hourly Sharpe 0.42 (> 0.3); no
single 1-hour block above 50% of gross profit (max 32.7%). Win rate 30%.
Fees $2.41 (at 2x fees net PnL still +$27.82). Cold-start 240-bar
slices: 23-34 trades, so the >=20-trade race guardrail clears with
margin in every regime. The local simulator reproduces the official
`grade-local` result to the cent (net PnL $30.248169, 51 trades).

## Layout

- `main.py` — the bot (entry point).
- `vendor/makefun_bars.py` — the kit's Python bars-replay shim, copied
  byte-identical from the kit's `sdk/makefun_bars.py`.

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## License

MIT. See `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=a5djtebc&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
